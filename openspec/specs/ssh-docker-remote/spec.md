# ssh-docker-remote Specification

## Purpose

Allows `hc-tui --remote` to connect to a `herdr-core` (`hc`) session running inside a Docker container on a remote SSH host using the `ssh+docker://` scheme over hc-tui's multiplexed SSH transport.

## Requirements

### Requirement: Target URI allowlist parsing and validation
The system SHALL accept `--remote` targets prefixed with `ssh+docker://` matching `ssh+docker://[ssh_user@]ssh_host[:port]/[container_user@]<container>` using strict ASCII allowlists and SHALL reject malformed, percent-encoded, scoped-IPv6, or unsafe targets with a usage error before spawning any child process.

#### Scenario: Basic SSH host and container target with session precedence
- **WHEN** the user supplies `--remote ssh+docker://host-a/dev-box` with `--session` omitted and `HC_SESSION` unset or empty
- **THEN** the target resolves to SSH host `host-a`, no SSH user, no SSH port, no container user, container `dev-box`, and session `default`

#### Scenario: Session resolution honors HC_SESSION and --session precedence
- **WHEN** `HC_SESSION=env-work` is set and the user supplies `--remote ssh+docker://host-a/dev-box` without `--session`, or additionally passes `--session cli-work`
- **THEN** omitting `--session` resolves to session `env-work`, and passing `--session cli-work` overrides `HC_SESSION` to resolve to `cli-work`

#### Scenario: Full target with SSH user, port, and container user
- **WHEN** the user supplies `--remote ssh+docker://alice@host-a:2222/1000:1000@dev-box --session work`
- **THEN** the target resolves to SSH user `alice`, SSH host `host-a`, SSH port `2222`, container user `1000:1000`, container `dev-box`, and session `work`

#### Scenario: Bracketed IPv6 SSH host canonicalization
- **WHEN** the user supplies `--remote 'ssh+docker://alice@[0:0::1]:2222/dev-box'` or `--remote 'ssh+docker://[::1]/dev-box'`
- **THEN** the target validates the bracketed IPv6 literal and canonicalizes its IPv6 representation (`ssh+docker://alice@[::1]:2222/dev-box` and `ssh+docker://[::1]/dev-box`)

#### Scenario: Malformed or hostile targets are rejected before spawn
- **WHEN** the user supplies an `ssh+docker://` target that is missing `/`, has extra `/` segments, has an empty host or container, has an SSH user outside `[A-Za-z0-9_][A-Za-z0-9_.-]*`, has an unbracketed host outside `[A-Za-z0-9][A-Za-z0-9._-]*` or a malformed dotted-numeric IPv4 form (such as `999.1.1.1` or `1.2.3.4.5`), has unmatched or stray brackets, has unbracketed IPv6, has a scoped IPv6 zone (`%eth0`), has percent-encoding (`%`), has shell punctuation (such as `;`, `$`, `*`, `?`, `#`), has a port with leading zeros or outside `1..=65535`, has a leading `-` in SSH user or host, or has an invalid container or container user identifier
- **THEN** endpoint resolution fails with a usage error referencing `ssh+docker://[ssh_user@]ssh_host[:port]/[container_user@]<container>` and spawns no child process

### Requirement: Local Docker environment isolation
The system SHALL NOT read, validate, or pin local `DOCKER_CONTEXT`, `DOCKER_HOST`, or local Docker configuration files when resolving an `ssh+docker://` target, and SHALL remove inherited local `DOCKER_HOST`, `DOCKER_CONTEXT`, `DOCKER_CONFIG`, `DOCKER_TLS_VERIFY`, and `DOCKER_CERT_PATH` from the spawned `ssh` child process environment to prevent accidental `SendEnv` forwarding.

#### Scenario: Inherited local Docker variables do not affect resolution or leak via SendEnv
- **WHEN** local `DOCKER_CONTEXT`, `DOCKER_HOST`, `DOCKER_CONFIG`, `DOCKER_TLS_VERIFY`, and `DOCKER_CERT_PATH` are set (including to invalid values) and the user connects to `--remote ssh+docker://host-a/dev-box`
- **THEN** endpoint resolution succeeds without passing `--context` to remote `docker` or adding local context to the preference key, and the spawned `ssh` child does not inherit those five local variables

#### Scenario: Explicit SSH config SetEnv and remote environment remain under user control
- **WHEN** the user configures an explicit OpenSSH `SetEnv` directive or remote login environment variable on the SSH host (or reuses an existing `ControlMaster`)
- **THEN** local env scrubbing does not block intentional SSH config or remote-side Docker environment selection

### Requirement: Single-layer remote docker exec command
The system SHALL execute `docker exec -i [-u <container_user>] <container> hc connect <quoted-session-flag>` on a POSIX-compatible remote SSH login shell without wrapping the container command in an inner shell (`sh -c`).

#### Scenario: Remote command omits container user flag when absent
- **WHEN** connecting to `ssh+docker://host-a/dev-box` for session `default`
- **THEN** the remote command passed to `ssh` is `docker exec -i dev-box hc connect '--session=default'`

#### Scenario: Remote command includes container user flag when specified
- **WHEN** connecting to `ssh+docker://alice@host-a/bob@dev-box` for session `work`
- **THEN** the remote command passed to `ssh` is `docker exec -i -u bob dev-box hc connect '--session=work'`

#### Scenario: Session names with shell metacharacters or leading dashes survive POSIX shell unquoting intact
- **WHEN** connecting with a session name containing spaces, single quotes, `$()`, semicolons, or a leading `-` (such as `--session=-work`, `my work`, `o'clock`, `a$(id)`, or `a;id`) on a POSIX-compatible remote login shell
- **THEN** the remote login shell unquotes the single POSIX-quoted word once so `docker exec` receives exact argv `["exec", "-i", ..., <container>, "hc", "connect", "--session=<session>"]` without executing shell substitutions or misparsing leading dashes as options

### Requirement: Multiplexed non-interactive SSH transport with fallback
The system SHALL open each `ssh+docker://` stream by spawning `ssh` with non-interactive hardening, disabled askpass prompts, optional `-p <port>`, opportunistic Unix `ControlMaster=auto` sharing using a transport- and 64-bit SHA-256 SSH-authority-namespaced `ControlPath` alongside `%C` when a usable control directory fits within the socket path bound (falling back cleanly to independent SSH connections otherwise), and bounded stderr diagnostic collection.

#### Scenario: SSH invocation uses non-interactive options and opportunistic ControlMaster when available
- **WHEN** opening a transport connection for `ssh+docker://alice@host-a/dev-box` on Unix with a usable control directory within the socket path bound
- **THEN** `ssh` is invoked with `-T`, `BatchMode=yes`, `ConnectTimeout=10`, `ServerAliveInterval=15`, `ServerAliveCountMax=4`, `ControlMaster=auto`, `ControlPath=<dir>/sd<tag>-%C` (where `<tag>` is the deterministic 13-character lowercase base32 encoding of the first 64 bits of SHA-256 over the transport domain and canonical SSH authority `[ssh_user@]<ssh_host>[:port]`), `ControlPersist=600`, `SSH_ASKPASS` removed, `SSH_ASKPASS_REQUIRE=never`, destination `alice@host-a`, and the remote `docker exec` command; concurrent initial opens succeed without error (allowing OpenSSH master-creation race fallback), subsequent streams to the same SSH authority (including different containers on the same host or equivalent IPv6 spellings) reuse an established master, and plain SSH (`Remote`) sockets (`<dir>/%C`) remain distinct from `ssh+docker://` sockets

#### Scenario: Distinct SSH config aliases with different SetEnv DOCKER_CONTEXT do not share a live ControlMaster
- **WHEN** two `~/.ssh/config` `Host` aliases with distinct 64-bit SHA-256 authority tags resolve to the same `(host, port, user)` with different `SetEnv DOCKER_CONTEXT` directives and the user connects via the second alias while the first alias's persistent `ControlMaster` is still active
- **THEN** each alias selects a distinct namespaced `ControlPath` socket, the second alias opens its own master and executes remote `docker exec` under its own `DOCKER_CONTEXT` rather than reusing the first alias's master, and subsequent streams to each alias still multiplex over that alias's own master (subject only to the negligible ~2^-64 per-pair residual collision probability of a 64-bit SHA-256 tag)

#### Scenario: SSH invocation falls back cleanly when ControlMaster directory is unavailable
- **WHEN** opening a transport connection off Unix, or when the control directory is absent, unsafe, or `<dir>/sd<tag>-%C` exceeds the `ControlPath` length bound
- **THEN** `ssh` omits `ControlMaster`, `ControlPath`, and `ControlPersist` options while retaining `-T`, non-interactive hardening, disabled askpass, destination, and remote `docker exec` command

#### Scenario: SSH port and IPv6 destination formatting
- **WHEN** opening a transport connection for `ssh+docker://alice@[::1]:2222/dev-box`
- **THEN** `ssh` receives `-p 2222` and destination `alice@::1` (without brackets) before the remote command

#### Scenario: Non-zero exit reports ssh+docker context and bounded stderr tail
- **WHEN** the `ssh` child process exits with a non-zero status and writes error output to stderr
- **THEN** the transport returns an exit error identifying the `ssh+docker` transport, the target host/container, the exit status, and the trimmed bounded stderr tail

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

### Requirement: User-visible UI drift state and restart guidance
The system SHALL latch and publish an event-driven core-identity drift notification whenever any `ssh+docker://` stream (subscription, RPC, or attach) fails with a `core.id` mismatch, waking an otherwise idle `hc-tui` UI once to surface a compact, action-first persistent restart notice (untruncated at narrow and standard widths) without swallowing bounded transient error/action notices, while degrading the primary endpoint status out of `Online`.

#### Scenario: Subscription, RPC-only, or attach-only core-ID mismatch wakes an idle UI and persists
- **WHEN** an otherwise idle, `Online` `hc-tui` session experiences a `core.id` mismatch on subscription, an independently opened RPC stream, or an independently opened attach stream (or if drift was latched before the UI subscribed) with no user input, watcher update, or manual redraw
- **THEN** the UI wakes via the event-driven drift notification without polling, displays a persistent notice identifying the remote core change and instructing the user to restart `hc-tui`, projects the primary endpoint status as `Attention` rather than `Online`, and preserves both across subsequent unrelated redraws without repeated spurious redraws

#### Scenario: Drift notice displays untruncated restart guidance at 40, 64, and 80 columns
- **WHEN** a drifted `hc-tui` session renders the persistent drift notice at terminal widths of 40 columns (narrow mobile banner), 64 columns (mobile banner threshold), and 80 columns (standard desktop card)
- **THEN** the rendered output contains the complete restart guidance untruncated at all three widths—showing the action-first title (`"Core changed — restart hc-tui"`) cleanly on the 1-row mobile banner at 40 and 64 columns without a truncated trailing body fragment, and showing both `"Core changed — restart hc-tui"` and `"Restart hc-tui to connect to the new core."` untruncated in the desktop card at 80 columns

#### Scenario: Drifted session shows bounded transient error/action notices without letting unbounded notices or passive update toasts mask restart guidance
- **WHEN** drift is latched and a transient error, action-refusal, or input-rejection notice is raised, a passive update check completes, or a pane carries an unbounded pane notice (`Terminal size` / `take_control`, `Input drain failed`, `Terminal error`, `Terminal disconnected`, `Terminal unavailable`, `Reconnecting`, or `Terminal loading`)
- **THEN** the transient error/action/input-rejection notice renders above the drift notice for its bounded 3-second lifetime (under the existing single-slot latest-notice-wins policy for newer errors, and uninterrupted by passive update toasts while drifted) and automatically returns to the persistent drift notice once its deadline expires, while unbounded pane notices (including `take_control`, so no take-control action is offered against a drifted core), offline banners, and passive update toasts never hide the persistent drift notice, and non-drifted sessions preserve their existing notice and update-toast behavior unchanged

### Requirement: Remote client behavior and preference identity
The system SHALL treat `ssh+docker://` endpoints as remote endpoints for all client behaviors and SHALL key saved preferences by distinct canonical encoded `(target, session)` identity without resolving `~/.ssh/config` aliases.

#### Scenario: Remote client lifecycle behaviors apply
- **WHEN** `hc-tui` runs against an `ssh+docker://` endpoint
- **THEN** `hc-tui` skips local core auto-start, permits starting inside an existing local `hc` terminal, suppresses local `self_caller` detection, suppresses local `branch_home` probing, enables remote clipboard image paste uploads, and expands `{machine}` in file-link openers to the canonical `ssh+docker://...` target for primary panes while preserving linked machine names for panes on other machines

#### Scenario: Canonical preference identity separates transports and explicit components while unifying equivalent IPv6 spellings
- **WHEN** resolving client preferences for SSH target `host-a`, local Docker target `docker://dev-box`, `ssh+docker://host-a/dev-box`, `ssh+docker://host-a:22/dev-box`, `ssh+docker://alice@host-a/dev-box`, `ssh+docker://host-a/bob@dev-box`, and equivalent IPv6 spellings `ssh+docker://[0:0::1]/dev-box` and `ssh+docker://[::1]/dev-box`
- **THEN** distinct transports, distinct containers, and explicit versus omitted SSH user or port each encode to distinct preference identities, while equivalent IPv6 spellings share the same canonical target and preference path

### Requirement: Privacy-redacted diagnostics
The system SHALL record `ssh+docker://` endpoints in diagnostic snapshots by transport kind `"ssh+docker"` only and SHALL NOT include any target host, port, user, or container identifier in snapshot output.

#### Scenario: Diagnostic snapshot redacts target details
- **WHEN** a diagnostic snapshot is generated for an `ssh+docker://alice@host-a:2222/bob@dev-box` session
- **THEN** the snapshot records `endpoints: [{"index": 0, "transport": "ssh+docker"}]` and contains none of `alice`, `host-a`, `2222`, `bob`, `dev-box`, or `ssh+docker://`

### Requirement: CLI help documents ssh+docker transport
The system SHALL document the `ssh+docker://` remote target syntax and behavior in `hc-tui --help`.

#### Scenario: Help output describes ssh+docker remote option
- **WHEN** the user runs `hc-tui --help`
- **THEN** the `--remote` option help text describes `ssh+docker://[ssh_user@]ssh_host[:port]/[container_user@]<container>` alongside SSH and `docker://`
