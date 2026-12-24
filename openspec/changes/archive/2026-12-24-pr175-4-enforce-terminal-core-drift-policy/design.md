# Design

## Context

See `proposal.md` for motivation and `specs/ssh-docker-remote/spec.md` for the behavioral contract. Currently:
- `CorePin` (`crates/hc-proto/src/endpoint/ssh_docker.rs`) splits `pinned: OnceLock<String>` and `drift_tx: watch::Sender<Option<CoreDrift>>`, continues accepting `expected` after drift latches, and has no pre-spawn or pre-publication check in `hc-proto` connection entrypoints or `SharedRpc`/`AttachConn`.
- `Watcher` (`crates/hc-proto/src/watch/actor/{mod.rs,apply.rs}`) pumps reconnects before entering `select!`, retries `CoreMismatch` on both lanes, does not watch `CorePin::subscribe_drift()`, and its biased `stop` branch calls `shutdown()` which publishes `Link::Stopped` without marking `inventory` offline or recording drift.
- `Pane` (`crates/hc-tui/src/app/pane/{tasks.rs,down.rs,open.rs,state.rs}`) retries `AttachError::Open(CoreMismatch)` in `State::Down`, does not discard pending input on permanent `Gone`, and `Pane::on_opened` calls `std::mem::replace(&mut self.state, State::Idle)` before checking `State::Opening`, allowing a queued same-generation `Opened` event to clobber `State::Gone { permanent: true }`. Meanwhile, `Closing` holds separate `writer_abort`, `reader_abort`, and `done` handles (`Closing::drop` aborts all three, whereas aborting `done` alone would detach the writer/reader tasks).
- `App` (`crates/hc-tui/src/app/{notices.rs,runtime.rs,shared.rs,...}`) prioritizes `recv_event` over `core_drift_rx` in `biased; select!`, does not cancel background RPC workers (`operations`, `seen_task`, `reap_task`, `waiting_task`, `branch`, `file_preview_task`, `image_read_task` which uses `spawn_blocking`, `machine_login`), and allows live actions/input/reconciles to fire after drift.

## Goals / Non-Goals

**Goals:**
- Define an explicit, deadlock-free linearization and gating policy for `CoreDrift` latch vs stream opens, handle publication, watcher shutdown, pane parking, drain cancellation, background worker cancellation, and UI input/action dispatch.
- Keep guarantees strictly honest and provable: scope hard rejection guarantees to operations admitted, verified, or published after the latch linearizes, and explicitly qualify already-in-flight OS spawns, wire bytes, and running `spawn_blocking` closures (while still failing closed at downstream gates and discarding late completions).
- Preserve multi-pane retained VT scrollback across projections, reconciliations, and focus changes, and keep Copy mode and `Ctrl+B q` detach working cleanly.

**Non-Goals:**
- Holding a global lock across `tokio::process::Command::spawn`, network `.await` points, or OS I/O syscalls.
- Redesigning drift notice copy, narrow-width rendering, or notice preemption order (handled by the separate drift-notice layout change).
- Hot-switching in-process to the new core without restarting `hc-tui`.

## Decisions

1. **Lock-order-safe single-mutex linearization in `CorePin`:**
   - Replace `pinned: OnceLock<String>` in `CorePinInner` with `state: Mutex<CorePinState>` (`{ pinned: Option<String>, drifted: Option<CoreDrift> }`) alongside `drift_tx: watch::Sender<Option<CoreDrift>>`.
   - **Critical lock-order invariant:** `CorePin`'s mutex is **never** held while calling any `watch::Sender` / `watch::Receiver` method (`send_replace`, `borrow`, `subscribe`). Tokio's `watch` channel uses an internal `RwLock` where `borrow()` holds a read guard and `send_replace()` acquires the write guard; never nesting `CorePin::state` with `watch` eliminates any AB-BA deadlock between two threads (one holding `watch::Ref` and calling `drifted()`/`check_drifted()`/`verify()`, while another calls the first-latching `verify()`). In accordance with Tokio `watch::Receiver::borrow` semantics, document explicitly on `CorePin::subscribe_drift` and `CorePin::verify` that a caller MUST NOT hold a `watch::Ref` across a drift-triggering `CorePin::verify()` on the **same** thread (callers should clone and immediately drop the borrow, or use `CorePin::drifted()` which never touches `watch`).
   - Linearization inside `CorePin::verify(core_id)`:
     1. Acquire `state` mutex:
        - If `state.drifted` is `Some(drift)` → return `Err(CorePinError::Mismatch { expected: drift.expected, actual: drift.actual })` immediately (even when `core_id == expected`).
        - If `core_id.trim().is_empty()` → return `Err(CorePinError::EmptyId)` without mutating `state`.
        - If `state.pinned` is `None` → store `Some(core_id.to_owned())` and return `Ok(())`.
        - If `state.pinned.as_deref() == Some(core_id)` → return `Ok(())`.
        - Otherwise (`expected != core_id`) → store `state.drifted = Some(drift.clone())`, release the mutex, and capture `drift` as `newly_latched`.
     2. **After releasing the mutex**, only the single thread that transitioned `state.drifted` from `None` to `Some` calls `self.0.drift_tx.send_replace(Some(newly_latched.clone()))` and returns `Err(CorePinError::Mismatch { .. })`.
   - `CorePin::drifted()` and `CorePin::check_drifted()` read `state.drifted` directly from `CorePin`'s mutex (not from `drift_tx.borrow()`), so they are immediately linearizable with `verify` even in the nanosecond window before `send_replace` runs and never contend with `watch::Ref` readers.

2. **Explicit gating model & in-flight qualifications across `hc-proto` streams:**
   - Every stream path applies up to three non-blocking `check_core_pin_drifted` / `verify_core_pin` gates (none hold locks across `.await`):
     1. **Pre-spawn admission gate** (`Client::connect_counted`, `Subscription::connect_counted`, `Attach::connect`, `AttachConn::open`, `SharedRpc::client`): any call reaching admission *after* drift latches returns `Err(CoreMismatch)` immediately with zero transport spawn.
     2. **In-handshake `hello` verification gate** (`verify_core_pin`): any transport spawn that crossed gate (1) *before* drift latched still linearizes through `CorePin::verify` upon receiving `hello`; if drift latched before `verify`, the stream closes immediately before `rpc.discover`, `events.subscribe`, or `terminal.attach` and without incrementing connected stats.
     3. **Pre-publication / cached-handle gate** (`SharedRpc::client` and `AttachConn`): checks `check_core_pin_drifted` (a) before returning a cached `Stage::Live` handle (clearing the slot if drifted) and (b) *after* `cell.get_or_try_init` resolves, before writing `Stage::Live` or returning the handle to the initiator or any concurrent `Stage::Connecting` waiter (clearing `Stage::Empty` and returning `Err(CoreMismatch)` if drift latched before publication).
   - **Explicit qualification of already-in-flight work:** Because locks are not held across OS syscalls or async `.await` points:
     - An open call that passed gate (1) before drift latched may still spawn its in-flight transport (caught at gate (2) before post-`hello` RPCs).
     - A core-A handshake that passed gate (2) (`verify(A)`) before drift latched may complete its in-flight `rpc.discover` or already-dispatched RPC frame before its handle is dropped/torn down (though gate (3) still blocks publishing it to `SharedRpc`/`AttachConn` waiters if drift latched before publication).
     - Bytes already written to an OS pipe/socket prior to teardown cannot be recalled.

3. **Consistent `Watcher` parking across pre-drifted `CorePin`, drift-first, and `stop()`-first orderings:**
   - Pass `endpoint.core_pin().cloned()` from `Watcher::connect_with_rpc` into `Actor` (keeping `Watcher::with_openers` backward-compatible with `None`).
   - Add `Backoff::disarm(&mut self)` to clear `next_at = None`.
   - Add `Actor::park_terminal(&mut self, reason: String)`:
     - Sets `self.parked_terminal = true`, calls `self.abort_pending()`, disarms `sub_backoff` and `rpc_backoff`, marks `self.inventory` offline (`Arc::make_mut(&mut self.inventory).set_offline(true)`) while preserving rows, records the reason in `self.notes` (`"core_drift"`), sets `self.link = Link::Stopped` and `self.rpc_link = Link::Stopped`, and publishes once.
   - **Pre-drifted `CorePin` before `pump()`:** At the start of `Actor::run` (BEFORE `sub_backoff.arm_now()`, `rpc_backoff.arm_now()`, and `self.pump()`), check `self.core_pin.as_ref().and_then(CorePin::drifted)`. If already `Some(drift)`, call `self.park_terminal(...)` immediately so zero initial opens are spawned, then wait only for `stop`.
   - **Stop/shutdown ordering parity:** In `Actor::shutdown(&mut self)` (reached when `App::on_core_drift` calls `self.watcher.stop()` and the biased `self.stop.changed()` arm wins before the drift arm), check `if self.parked_terminal || self.core_pin.as_ref().and_then(CorePin::drifted).is_some()` and ensure `self.inventory` is marked offline (`set_offline(true)`) and the drift note is recorded before publishing `Link::Stopped` on both lanes. Both drift-first and `stop()`-first orderings therefore publish the exact same offline `Stopped` view.

4. **Race-safe `Pane::park_permanent`, `Closing` drain abort, and `on_opened` guard:**
   - Extract `next_route() -> u64` (sharing `Pane::spawn`'s `NEXT_ROUTE` atomic) and bump `self.generation = next_route()` inside `Pane::park_permanent(&mut self, reason: String)` so every already-queued `PaneEv::{Opened, Out, Failed, Ended, WriterProgress, WriterFailed}` for the previous generation is dropped as stale by `on_event_applied`.
   - Guard `Pane::on_opened` (`crates/hc-tui/src/app/pane/open.rs`) with `if !matches!(self.state, State::Opening { .. }) { return; }` BEFORE `std::mem::replace(&mut self.state, State::Idle)`, ensuring a stale `Opened` can never clobber `State::Gone { permanent: true }`.
   - Inside `Pane::park_permanent(&mut self, reason: String)`:
     1. Extract `let spec = self.spec().cloned();`.
     2. Bump `self.generation = next_route();`.
     3. Call `self.teardown(false)` (aborts in-flight open or live reader/writer without clearing `self.vt`).
     4. For every `Parked` in `self.parked.drain(..)`, abort `reader` and `writer`; then call `self.closing.clear()`, which invokes `Drop for Closing` to abort **`writer_abort`**, **`reader_abort`**, AND **`done`** (ensuring no detached drain writer/reader keeps sending queued input!).
     5. Call `self.discard_pending_incarnation()` and `self.wire_lost()` (preserving `self.vt` for scrollback inspection).
     6. If `Some(spec)`, set `self.state = State::Gone { spec, reason, permanent: true }`; otherwise stay `State::Idle`.
   - Generalize `unsupported: bool` on `PaneEv::Failed` (`tasks.rs`, `down.rs`) to `permanent: bool` (true for `CallError::Unsupported` and `AttachError::Open(Error::CoreMismatch { .. })`), and discard pending input (`discard_pending_incarnation()`) on permanent failure.

5. **`App` drift synchronization, full background-worker cancellation (including `spawn_blocking` late-completion guard), direct path guards, and multi-pane scrollback:**
   - Retain `core_pin: Option<CorePin>` alongside `core_drift_rx` on `App`.
   - Add `App::sync_core_drift(&mut self) -> bool`: checks `self.core_drift.is_some()`, then checks `self.core_pin.as_ref().and_then(CorePin::drifted)` (reading `CorePin`'s mutex directly without touching `watch::Ref`) and `self.core_drift_rx` (cloning and immediately dropping any `watch::Ref`), invoking `self.on_core_drift(drift)` if newly observed.
   - In `App::run` (`runtime.rs`): place `core_drift_event` ahead of `recv_event` in `tokio::select! { biased; ... }` AND call `self.sync_core_drift()` at the entry of `drain_input_batch` / `on_input` and `try_submit_action`.
   - In `App::on_core_drift(&mut self, drift)`:
     - Stop `self.watcher.stop()`, mark `self.view.inventory_mut().set_offline(true)`, set `self.view.link = Link::Stopped` and `self.view.rpc = Link::Stopped`.
     - Permanently park `self.pane`, every pane in `self.observers` (retaining their `Vt` buffers in `self.observers`!), and any open `self.popup` / `self.command_overlay` / `self.peek` pane; tear down and clear `self.size_leases` and `self.machine_login`.
     - Cancel/abort ALL background RPC worker task handles and drop their queues:
       - `self.operations = None;`
       - `if let Some(t) = self.seen_task.take() { t.abort(); }`
       - `if let Some(t) = self.reap_task.take() { t.abort(); } self.reap_tx = None;`
       - `if let Some(t) = self.waiting_task.take() { t.abort(); } self.waiting_due = None;`
       - `self.branch.stop();`
       - `if let Some(t) = self.file_preview_task.take() { t.abort(); }`
       - `if let Some(t) = self.image_read_task.take() { t.abort(); } self.image_read = None; self.image_read_seq = self.image_read_seq.wrapping_add(1);`
       - suppress `self.default_workspace`.
     - **`spawn_blocking` qualification for `image_read`:** Because `image_read_task` uses `tokio::task::spawn_blocking`, `JoinHandle::abort()` cannot preempt an already-executing blocking closure; bumping `image_read_seq`, clearing `self.image_read`, AND guarding `on_image_read_done` with `if self.sync_core_drift() { return; }` ensures any late `ImageReadDone` is unconditionally discarded without calling `terminal.put` or replaying held terminal input.
   - **Direct RPC / input / attach guards when `self.sync_core_drift()` is true:**
     - `try_submit_action`: immediately refuse with `"Restart required"` / `"Remote core changed; restart hc-tui."`.
     - Direct non-`Store` RPC triggers: short-circuit `mark_active_seen`, `reap`, `waiting`, `branch`, `file_preview` remote reads, `image_paste` / file-drop remote uploads, and `machines` popup `refresh_machines` / `machine login`.
     - Pane routing & reconciliation (`routing.rs`, `multipane.rs`, `tiled_geometry.rs`): when `self.core_drift.is_some()`, never spawn new attaches and never evict/drop existing parked `self.observers` or `self.pane` VTs across focus changes or view projections; verify wheel scroll, `Shift+PageUp`/`PageDown`, text selection, and Copy mode (`Ctrl+B [`) resolve via `displayed_pane(&id)` / `displayed_pane_mut(&id)` across all displayed split panes, while `Ctrl+B q` (`KeybindAction::Detach`) remains unblocked.

## Risks / Trade-offs

- **[Brief window between `CorePin` mutex release and `watch::Sender::send_replace`]** → `CorePin::drifted()` / `check_drifted()` and `App::sync_core_drift()` read `CorePin`'s mutex directly (never waiting on `watch`), while `watch` wakes idle async tasks promptly without any AB-BA lock-ordering cycle.
- **[In-flight `spawn_blocking` clipboard/file reader cannot be forcibly killed mid-syscall]** → Qualified explicitly in spec and design; late `ImageReadDone` messages are discarded via `image_read_seq` and `sync_core_drift()`, so zero remote uploads or input replays occur.
- **[Existing tests in `endpoint_ssh_docker.rs` and `client_ssh_docker.rs`]** → Update `endpoint_ssh_docker.rs` for terminal `CorePin::verify` after drift and split `client_ssh_docker.rs`'s three core-B handshake checks onto fresh endpoints alongside deterministic barrier-based race tests at each gate.
