# Spec Delta

## MODIFIED Requirements

### Requirement: In-negotiation core identity pinning for differing core IDs
The system SHALL validate and atomically pin the first non-empty `hello.core.id` from a supported `hello` reply during handshake negotiation across all `ssh+docker://` streams (subscription, shared/counted RPC, and dedicated/shared attach) and reconnects, failing closed before any post-`hello` operation if a differing `core.id` is observed and permanently rejecting all verifications, stream admissions, and handle publications gated after drift latches (including for the original `core.id`).

#### Scenario: Reconnect to the same core ID succeeds after transport loss
- **WHEN** an `ssh+docker://` stream reconnects after a drop or container/core restart preserving core state and negotiates the same `hello.core.id` while no drift has latched
- **THEN** the handshake succeeds and normal operation resumes

#### Scenario: Invalid or unsupported hello never pins and empty core ID is rejected
- **WHEN** a peer returns an unsupported protocol generation, refuses framing where required, or returns an empty or whitespace-only `hello.core.id`
- **THEN** negotiation fails without pinning any `core.id` and without issuing post-`hello` requests or counting the stream as connected

#### Scenario: Differing core ID fails closed before any post-hello operation
- **WHEN** a subsequent `ssh+docker://` stream or reconnect (subscription, counted/shared RPC, or dedicated/shared attach) receives a `hello.core.id` differing from the atomically pinned value (including concurrent first handshakes with differing IDs)
- **THEN** the mismatched connection closes immediately without sending `rpc.discover`, `events.subscribe`, or `terminal.attach`, without publishing a client/subscription/attach handle, and without incrementing the connected counter

#### Scenario: Latched drift permanently fails closed for operations admitted, verified, or published after the latch
- **WHEN** core-identity drift has latched on an `ssh+docker://` endpoint and any caller subsequently enters a pre-spawn admission check, invokes core verification (including with the originally pinned ID), awaits a concurrent `shared_rpc` or shared attach open reaching its post-connect publication gate, or requests a cached handle
- **THEN** every verification, pre-spawn admission check, cached-handle lookup, and handle publication gated after the latch fails closed with `CoreMismatch` carrying the first latched drift without spawning a transport or publishing a handle (while operations that had already crossed a prior gate before the latch—such as an already-in-flight transport spawn, an already-verified core-A handshake mid-`rpc.discover`, or bytes already written to a live socket—cannot be retroactively recalled, any in-flight spawn whose `hello` verification runs after the latch still fails closed before post-`hello` operations)

#### Scenario: Cloned or restored state sharing an identical core ID is outside core-ID detection
- **WHEN** two distinct remote containers or Docker daemons share cloned or restored `herdr-core` state with the exact same `hello.core.id`
- **THEN** `core.id` pinning accepts both handshakes because core-ID detection is scoped to differing core IDs rather than daemon or container instance identity

## ADDED Requirements

### Requirement: Terminal post-drift parking across watcher, panes, and actions
Once a `core.id` mismatch occurs or drift latches on an `ssh+docker://` endpoint, the system SHALL treat the condition as terminal across the watcher, panes, background workers, and UI actions: halting automatic reconnects, discarding pending human input, cancelling background RPC workers, refusing newly dispatched input and RPC actions, and preserving displayed scrollback inspection and `Ctrl+B q` detach until `hc-tui` is restarted.

#### Scenario: Watcher parks both lanes offline without further reconnect attempts regardless of stop ordering or pre-latched drift
- **WHEN** the watcher observes `CoreMismatch` on its subscription or RPC lane, observes a latched `CoreDrift` on the endpoint's `CorePin`, is started with a `CorePin` that is already drifted, or receives `stop()` concurrently with latched drift
- **THEN** the watcher tears down both live connections, aborts in-flight opens and refreshes, disarms both reconnect backoff timers, preserves the last inventory marked offline with drift noted, parks both lanes in `Stopped`, and spawns zero automatic reconnect opens after parking (including zero initial opens when started with an already-drifted `CorePin`)

#### Scenario: Panes park permanently, invalidate stale queued events, abort drain tasks, discard pending human input, and preserve multi-pane scrollback
- **WHEN** a pane open fails with `CoreMismatch` or `App` processes a latched `CoreDrift` while panes are `Opening`, `Live`, or `Down` (including with buffered pasted/typed input, parked or closing drain routes with reader/writer tasks, or same-generation `Opened`/`Out`/`WriterProgress` events already queued on the pane channel)
- **THEN** affected panes invalidate their prior event generation, abort parked and closing drain tasks (including closing `writer_abort`, `reader_abort`, and `done`), discard all buffered pending human input, transition to permanently parked `Gone` state with zero reconnect timers armed, ignore stale queued events so permanent `Gone` cannot regress to `Idle` or reattach, reject subsequent keyboard/paste input, and preserve displayed VT scrollback across multiple split panes through subsequent projections and focus changes

#### Scenario: Background RPC workers are cancelled and newly dispatched actions are refused while detach and scrollback inspection remain available
- **WHEN** drift latches on the primary endpoint and the user attempts layout edits, remote uploads/reads, or other RPC actions (including input arriving concurrently with latched drift, or a late completion from an already-running `spawn_blocking` clipboard/file reader), inspects scrollback (via scrolling or copy mode across displayed panes), or presses `Ctrl+B q` to detach
- **THEN** `App` synchronizes drift before dispatching input or actions, cancels background async RPC worker tasks, discards late completions from any already-running blocking reader without issuing remote uploads or replaying input, refuses newly dispatched state-mutating or remote RPC actions (acknowledging any RPC frame already written to the wire prior to cancellation cannot be recalled), preserves scrollback inspection on retained VT buffers, and lets `Ctrl+B q` detach cleanly
