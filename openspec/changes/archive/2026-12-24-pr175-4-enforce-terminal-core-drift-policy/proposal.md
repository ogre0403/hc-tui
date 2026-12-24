# Proposal

## Why

Once `CoreDrift` latches on an `ssh+docker://` endpoint, the UI instructs the user to restart `hc-tui` and downgrades the primary endpoint to `Attention` (removing it from workspace navigation), yet the runtime still contradicts that restart-required contract: `Watcher` (up to 30s backoff) and `Pane` (up to 8s backoff) keep spawning background reconnect attempts, `CorePin` still accepts handshakes from the original core A while rejecting core B, background RPC workers and live layout/input actions on an existing core-A connection can still fire, and a `Down` pane can continue buffering pasted/typed input that would flush if core A returned.

## What Changes

- Linearize `CorePin` state (`pinned` and `drifted`) under a single mutex and publish the one-shot `watch::Sender::send_replace` *outside* that mutex (preventing any AB-BA lock-order deadlock with `watch::Ref` readers), so once `CoreDrift` latches, every subsequent `CorePin::verify` / `check_drifted` call (including for the original core ID) fails closed with the first latched drift.
- Gate all `hc-proto` connection entrypoints (`Client::connect_counted`, `Subscription::connect_counted`, `shared_rpc`, `Attach::connect`, and `AttachConn`) at pre-spawn admission, in-handshake `hello` verification, and pre-publication (`SharedRpc` / `AttachConn` cached handles and `Connecting` waiters), scoping guarantees cleanly to operations admitted or gated after the latch linearizes while qualifying already-dispatched in-flight operations.
- Treat `Error::CoreMismatch` and any latched `CoreDrift` on the endpoint's `CorePin` (including a `CorePin` already drifted before `Watcher` starts) as terminal and non-retryable in `Watcher`: tear down both lanes, abort in-flight opens/fetches, disarm both backoff timers, mark inventory offline while preserving its rows, record the drift note, and park both links in `Link::Stopped` consistently across both drift-first and `watcher.stop()`-first shutdown orderings.
- Treat `AttachError::Open(Error::CoreMismatch { .. })` as permanent in `Pane` (`tasks.rs`, `down.rs`), fix `Pane::on_opened` so stale `Opened` events cannot overwrite non-`Opening` states, and add `Pane::park_permanent` (bumping route generation to invalidate queued events, aborting parked routes and clearing `Closing` drains so `writer_abort`, `reader_abort`, and `done` all abort, discarding pending human input, preserving `vt`, and entering `State::Gone { permanent: true }`).
- In `App`, synchronize `CorePin::drifted()` / `core_drift_rx` before dispatching input/actions (and prioritize the drift arm in `App::run`), permanently park `self.pane`, visible `self.observers`, and active popup/overlay/peek panes while preserving multi-pane retained `Vt` scrollback across projections and focus changes, cancel all background RPC worker task handles (`operations`, `seen`, `reap`, `waiting`, `branch`, `file_preview`, `image_read` with late-completion discard for `spawn_blocking`, `machine_login`), guard all direct RPC/input/attach paths, and keep scrollback inspection (scrolling, copy mode) and `Ctrl+B q` detach working cleanly.
- Add deterministic barrier-based concurrency and regression tests across every seam, plus `docs/remote.md` and `CHANGELOG.md` (`Unreleased`) updates.

## Capabilities

### New Capabilities

<!-- None -->

### Modified Capabilities

- `ssh-docker-remote`: Update `In-negotiation core identity pinning for differing core IDs` with linearized terminal fail-closed semantics after drift latches (scoped to operations admitted/verified/published after latch, with explicit in-flight qualification), and add `Terminal post-drift parking across watcher, panes, and actions` defining the consistent non-retryable post-drift operating policy.

## Impact

- Affected `hc-proto` files:
  - `crates/hc-proto/src/endpoint/ssh_docker.rs` (`CorePin` single-mutex linearization with lock-free-of-mutex `watch` publish, `check_drifted`, `verify`)
  - `crates/hc-proto/src/client/{mod.rs,shared_rpc.rs,error.rs}`
  - `crates/hc-proto/src/subscribe/mod.rs`
  - `crates/hc-proto/src/client/attach/{conn.rs,open.rs}`
  - `crates/hc-proto/src/watch/{mod.rs,refresh.rs,actor/mod.rs,actor/apply.rs}`
- Affected `hc-tui` files:
  - `crates/hc-tui/src/app/pane/{mod.rs,state.rs,tasks.rs,down.rs,open.rs,events.rs,lifecycle.rs}`
  - `crates/hc-tui/src/app/{notices.rs,runtime.rs,shared.rs,routing.rs,multipane.rs,tiled_geometry.rs,input_dispatch.rs,branch_probe.rs,image_paste.rs,machines.rs,seen.rs,reap.rs,waiting.rs}`
  - `crates/hc-tui/src/project.rs`
- Affected tests and docs:
  - `crates/hc-proto/tests/endpoint_ssh_docker.rs`
  - `crates/hc-proto/tests/client_ssh_docker.rs`
  - `crates/hc-tui/src/app/mod_tests/ssh_docker_endpoint.rs`
  - `docs/remote.md`, `CHANGELOG.md` (`Unreleased`)
