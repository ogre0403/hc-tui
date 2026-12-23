# Design

## Context

`hc-tui` currently resolves `--remote` into two remote endpoint variants in `crates/hc-proto/src/endpoint/mod.rs`:
- `Endpoint::Remote(Remote)` for SSH targets (`ssh -T -o BatchMode=yes ... [ControlMaster] <target> "hc connect --session '<session>'"`).
- `Endpoint::Docker(Docker)` for local `docker://[user@]<container>` targets (`docker [--context=<ctx>] exec -i [-u <user>] <container> hc connect --session=<session>`).

Both variants share `PipeChild` in `crates/hc-proto/src/transport/child.rs` for stdio pipe ownership, bounded 8 KiB stderr tail collection, graceful stdin-EOF close, and child reaping. In `hc-tui`, `cli_endpoint.rs` maps an `Endpoint` to shared RPC, shared attach multiplexing, preference keying, nesting checks, local core auto-start suppression, remote image paste, and privacy-redacted diagnostics.

See `proposal.md` for motivation and `specs/ssh-docker-remote/spec.md` for normative requirements.

## Goals / Non-Goals

**Goals:**
- Support `ssh+docker://[ssh_user@]ssh_host[:port]/[container_user@]<container>` as a first-class `--remote` endpoint in `hc-proto` and `hc-tui`.
- Validate every URI component with strict ASCII allowlists before spawning any child process, blocking option injection, shell punctuation, SSH config `%` token expansion, and malformed IP forms.
- Reuse hc-tui's existing non-interactive SSH options, askpass suppression, and opportunistic Unix `ControlMaster=auto` connection sharing (with clean fallback when no usable control directory exists) across all three steady-state streams (subscription, shared RPC, shared attach).
- Avoid two-layer shell escaping by invoking `docker exec -i [-u <container_user>] <container> hc connect '--session=<session>'` directly on a POSIX-compatible remote login shell without wrapping the container command in `sh -c`.
- Detect differing `hello.core.id` values inside handshake negotiation before any post-`hello` operation across all streams and reconnects, failing closed and surfacing a persistent UI drift state with restart guidance.
- Keep all source files cohesive and under ~400 lines by placing `SshDocker` parsing/formatting in a dedicated `crates/hc-proto/src/endpoint/ssh_docker.rs` module and sharing validation/SSH-option helpers with `docker.rs` and `endpoint/mod.rs`.

**Non-Goals:**
- Probing or pinning the remote host's Docker CLI context or container instance ID during offline endpoint resolution (unlike local `docker://`, `endpoint::resolve` performs no network/SSH calls; remote daemon/context drift is narrowed to local `DOCKER_*` `SendEnv` scrubbing plus differing-`hello.core.id` pinning).
- Guaranteeing detection of two distinct live daemons or containers that share cloned/restored `herdr-core` state with the exact same permanent `core.id`.
- Custom client-side single-flight SSH master daemonization (connection sharing uses OpenSSH's native opportunistic `ControlMaster=auto`, matching `Endpoint::Remote`).
- Custom remote `docker` executable paths, `sudo docker`, or remote `docker --context` overrides (the remote host's default non-interactive `PATH` and active Docker context are used).
- Supporting non-POSIX remote login shells (`csh`, `tcsh`, `fish`, PowerShell, `nu`) for session names containing single quotes or shell metacharacters.
- Supporting percent-encoding (`%xx`) or scoped IPv6 zone IDs (`[fe80::1%eth0]`) in `ssh+docker://` URIs.
- Running a login shell inside the container (consistent with local `docker://`, `hc` must be on the container's default `PATH`).
- Automatic remote or container core startup (consistent with SSH and `docker://`).
- Modifying `hc` (`herdr-core`) or `hc machine add --via`.

## Decisions

### 1. URI Syntax & Strict Allowlist Grammar
- **Choice**: `ssh+docker://[ssh_user@]ssh_host[:port]/[container_user@]<container>`.
  - Split the remainder after `ssh+docker://` on the first `/` into `(ssh_part, docker_part)`; reject if `/` is absent or if `docker_part` contains another `/`.
  - Reject percent-encoding (`%`), whitespace, control characters, `?`, `#`, and scoped IPv6 zone IDs everywhere.
  - **`ssh_user`** (optional, before a single `@` in `ssh_part`): must match `[A-Za-z0-9_][A-Za-z0-9_.-]*` (reusing `docker.rs`'s `is_valid_user_seg`, preventing leading `-`, `%` SSH config token injection, and punctuation).
  - **`ssh_host`**:
    - **Bracketed IPv6 (`[<addr>]`)**: starts with `[`, ends with `]`, contains no extra brackets or `%`, and `<addr>` parses with `std::net::Ipv6Addr::from_str`. Stored and displayed using `Ipv6Addr::to_string()` so equivalent IPv6 spellings (e.g., `[0:0::1]` and `[::1]`) canonicalize identically.
    - **Unbracketed host / IPv4 / `~/.ssh/config` alias**: must not contain `[` or `]`, must match `[A-Za-z0-9][A-Za-z0-9._-]*`, and if it contains `.` and consists solely of ASCII digits and `.`, it must parse cleanly with `std::net::Ipv4Addr::from_str` (rejecting malformed IP-like forms such as `999.1.1.1`, `1.2.3.4.5`, or `1..2`).
  - **`ssh_port`** (optional, after `:`): non-empty ASCII digits with no leading `0`, parsing as `u16` in `1..=65535`.
  - **`container_user` & `container`** (in `docker_part`): reuse `is_valid_user` and `is_valid_container` from `endpoint/docker.rs`.
- **Rationale**:
  - Rejects hostile punctuation (e.g., `foo;bar`), option-like values (`-oProxyCommand=...`), unmatched brackets, SSH `%` token expansion, and malformed IPv4/IPv6 strings before spawning any child process.
  - Mirrors `docker://[user@]<container>` after `/`, allowing distinct SSH and container users without query strings (`?user=...`) that trigger globbing in unquoted `zsh` for common non-IPv6 targets (bracketed IPv6 URI targets still require quoting in shells because `[...]` is a glob pattern, and docs will quote IPv6 examples explicitly).
- **Alternatives considered**:
  - Loose denylist validation (matching `Remote::check_target`): lets malformed destinations like `foo;bar` or `%h` reach `ssh` before failing.
  - Query parameter `?user=<cuser>`: requires shell quoting in `zsh` even for plain hostnames and diverges from `docker://[user@]<container>`.

### 2. Single-layer Remote Command for POSIX Login Shells
- **Choice**: Pass `docker exec -i [-u <container_user>] <container> hc connect <shell_quote("--session=<session>")>` as the single remote command argument to `ssh`.
- **Rationale**:
  - OpenSSH passes the remote command string to the remote account's login shell once; `docker exec` then calls `execve` inside the container directly with separate arguments `["hc", "connect", "--session=<session>"]`.
  - Eliminates double shell escaping (unlike `hc machine add --via`, which receives an opaque shell command string and therefore needs `sh -c`).
  - Joining `--session=` with `<session>` inside one POSIX single-quoted word protects both against remote POSIX shell metacharacters (spaces, `'`, `$()`, `;`) and against leading-dash session names (`-work`, passed locally via `--session=-work`) being misparsed as flags by `hc connect`.
  - Explicitly scoped to POSIX-compatible remote login shells (`sh`, `dash`, `bash`, `zsh`, `ksh`), matching `Endpoint::Remote::line()`, and verified by executing the generated command string under real `/bin/sh` (and `bash` when available) against a harmless stub `docker`.
- **Alternatives considered**:
  - Wrapping in `sh -c` inside the container: introduces a second shell-parsing layer, requires `/bin/sh` in minimal containers, adds a process per stream, and does not load login profiles anyway.

### 3. SSH Transport, Opportunistic ControlMaster Sharing, and Local Env Scrubbing Boundary
- **Choice**:
  - Extract a `pub(super) fn ssh_base_argv(control_dir: Option<&Path>) -> Vec<OsString>` helper in `endpoint/mod.rs` shared by `Remote::argv` and `SshDocker::argv`.
  - When `control_dir` is `Some(dir)` on Unix and `dir/%C` fits within `CONTROL_PATH_MAX`, include `ControlMaster=auto`, `ControlPath=<dir>/%C`, and `ControlPersist=600`; when `None` (off Unix, absent/unsafe dir, or overlong path), omit those options so each stream falls back cleanly to its own SSH connection.
  - Connection sharing is **opportunistic** (matching `Endpoint::Remote`): if concurrent initial `ssh` processes start before a master socket exists, OpenSSH allows the race loser to fall back cleanly to an independent connection; once a master socket exists, subsequent streams to the same target reuse it, and `%C` isolates distinct users/ports onto distinct control sockets.
  - When `ssh_port` is `Some(port)`, emit `-p <port>` before the destination. Format the SSH destination as `[ssh_user@]<raw_host>` (omitting brackets around IPv6 addresses, since OpenSSH takes `::1` or `alice@::1` rather than `[::1]` without an `ssh://` prefix).
  - In `transport::ssh_docker`, disable askpass (`SSH_ASKPASS` removed, `SSH_ASKPASS_REQUIRE=never`) and remove inherited local `DOCKER_HOST`, `DOCKER_CONTEXT`, `DOCKER_CONFIG`, `DOCKER_TLS_VERIFY`, and `DOCKER_CERT_PATH` from the `ssh` child process environment. This prevents those five inherited local variables from leaking via OpenSSH `SendEnv`, while leaving explicit OpenSSH `SetEnv` rules, remote login environment variables, and an existing `ControlMaster`'s environment under user control.
  - Add `ExitKind::SshDocker` (`Display` as `"ssh+docker on"`) using `sd.exit_target()` (`[ssh_user@]<host_display>[:port]/<container>`).
- **Rationale**: Keeps SSH hardening and multiplexing consistent with `Endpoint::Remote`, states the exact boundaries of `ControlMaster=auto` and local env scrubbing honestly, and gives actionable exit diagnostics.

### 4. In-Negotiation Core Identity Pinning and Event-Driven UI Drift State
- **Choice**:
  - Attach a shared `CorePin` (`Arc<CorePinInner>`) to `SshDocker` (ignored by `PartialEq` so target equality compares only parsed configuration fields). `CorePinInner` holds:
    - `pinned: OnceLock<String>` — atomically records the first valid non-empty `hello.core.id` (concurrent first handshakes pick exactly one winner).
    - `drift_tx: tokio::sync::watch::Sender<Option<CoreDrift>>` (initialized to `None`) — latches the first observed mismatch via `send_if_modified(|slot| if slot.is_none() { *slot = Some(drift); true } else { false })`, providing both durable latched state (`drifted()`) and event-driven notification (`subscribe_drift()`).
  - Pass `endpoint.core_pin()` (`Option<&CorePin>`) directly into handshake negotiation in ALL three counted/connect paths — BEFORE any post-`hello` operation:
    - **`Client::connect_counted` -> `Client::negotiated(..., pin)`**: validate `pin.verify(&hello.core.id)` immediately after `wire::negotiate` succeeds (which already verified protocol generation and framing), **before** spawning tasks, sending `rpc.discover`, publishing a `Client` handle, or calling `stats.connected()`.
    - **`Subscription::connect_counted` -> `Subscription::negotiated(..., pin)`**: validate `pin.verify(&hello.core.id)` immediately after `hello` + `Capabilities::new(&hello)` succeed, **before** checking `EVENTS_SUBSCRIBE`, sending `events.subscribe`, or calling `stats.connected()`.
    - **`attach::Conn::connect` -> `Conn::negotiate(..., pin)`**: validate `pin.verify(&hello.core.id)` immediately after `wire::negotiate` succeeds, **before** calling `Conn::spawn`, sending `terminal.attach`, or calling `stats.connected()`. (Covers both dedicated `Attach::connect` and shared `AttachConn`.)
  - `CorePin::verify` rules:
    - Empty or whitespace-only `core.id` returns `Error::Shape("hello core.id is empty")` without pinning anything and without latching drift.
    - Unsupported generation / non-framed / malformed `hello` fails before `verify` is ever called, so an invalid `hello` can never poison the pin.
    - If `hello.core.id != pinned`, latch `drift` on `drift_tx`, drop `reader`/`writer`, close `guard` via `close_eof()`, and return a dedicated `Error::CoreMismatch { expected, actual }` — guaranteeing the mismatched peer received `hello` and nothing else.
  - **Event-driven UI drift surfacing (`hc-tui`)**:
    - `cli_endpoint::apply_endpoint_app` passes `endpoint.core_pin().cloned()` to `App::set_core_pin`.
    - `set_core_pin` immediately checks `pin.drifted()` to handle any mismatch latched before `App` subscribed; otherwise it stores `core_drift_rx = Some(pin.subscribe_drift())`.
    - `crates/hc-tui/src/app/runtime.rs` adds a `tokio::select!` arm awaiting `rx.wait_for(Option::is_some)` (resolving immediately if drift latched between subscribe and first poll, with zero idle polling).
    - On the first drift event, `on_core_drift` latches `self.core_drift = Some(drift)`, clears `self.core_drift_rx = None` (disarming the select arm permanently so no repeated redraws occur), recomputes the primary endpoint projection (`refresh_projection()`), and marks the screen dirty.
    - While `self.core_drift.is_some()`, `app/notices.rs` renders a persistent notice (`"Remote core identity changed"` / `"The remote container or Docker context now answers as a different core. Restart hc-tui to connect to it."`) and `project.rs` degrades the primary endpoint status out of `Online` to `Attention` (`! attention`), persisting across subsequent unrelated redraws and view updates.
- **Scope & residual limitation**:
  - Pinning `hello.core.id` catches any context switch or container replacement whose core has a differing `core.id` (the normal case for distinct daemons or freshly initialized containers), while allowing normal `hc server restart`, `docker restart`, and network reconnects that preserve core state.
  - It does **not** detect two distinct live daemons or containers whose `herdr-core` state directory was cloned or restored with the exact same permanent `core.id`; this limitation is explicitly documented and tested.
- **Alternatives considered**:
  - Checking `core.id` only after `Client::connect` / `Subscription::connect` return: too late — `rpc.discover` and `events.subscribe` would already have been sent to the wrong core.
  - Relying on `Watcher`'s `Link::Offline` notice alone: fails to surface RPC-only or attach-only mismatches in the UI and leaves the sidebar showing `online` or generic `reconnecting`.
  - Probing remote Docker daemon/container instance IDs via extra `ssh ... docker inspect` calls on every stream: adds extra SSH round-trips and remote CLI fragility without eliminating container-internal core swaps.

### 5. Canonical Preference Identity and Client Integration (`hc-tui`)
- **Choice**:
  - `Endpoint::SshDocker` returns `is_remote() == true`, `diag_transport() == "ssh+docker"`, and `remote_target() == Some(sd.display_target())`.
  - `display_target()` formats `ssh+docker://[ssh_user@]<host_display>[:port]/[container_user@]<container>` using canonical `Ipv6Addr::to_string()` (bracketed) and decimal `u16` port.
  - `cli_endpoint::apply_endpoint_shell` passes `&sd.display_target()` and `&sd.session` to `shell.with_remote_endpoint` (which encodes length-prefixed `(target, session)` and hashes it via 64-bit FNV-1a).
  - Preference identity intentionally preserves textual `~/.ssh/config` aliases and distinguishes explicit vs omitted SSH user or port (e.g., `host-a` vs `host-a:22` vs `alice@host-a`), matching `Endpoint::Remote`, while unifying equivalent IPv6 spellings (`[0:0::1]` and `[::1]`).
  - `apply_endpoint_app`, `self_caller`, `core_start::kick_with`, and `nesting::check` treat `Endpoint::SshDocker` identically to other remote endpoints.
- **Rationale**: Keeps preference isolation predictable without parsing `~/.ssh/config`, ensures `{machine}` expansion passes an unambiguous canonical target, and maintains diagnostic privacy.

## Risks / Trade-offs

- **[Cloned or restored core state sharing identical `core.id` across distinct daemons/containers]** → Mitigation: Explicitly scope the guarantee to differing `core.id` values in specs, docs, and tests; document that cloned/restored state with identical `core.id` is not distinguished.
- **[Remote non-POSIX login shell (e.g., `csh`, `tcsh`, `fish`, `nu`, PowerShell)]** → Mitigation: Explicitly scope and document POSIX-compatible remote login shells as supported for session names with quotes/metacharacters, matching `Endpoint::Remote`, and test real `/bin/sh` (and `bash`) unquoting end to end.
- **[Intentional container recreation with wiped state triggers `core.id` drift fail-closed]** → Mitigation: Persistent UI drift notice and `! attention` status clearly explain the cause and instruct restarting `hc-tui` to attach to the new core.
- **[OpenSSH `SetEnv` or existing `ControlMaster` environment influencing remote `docker`]** → Mitigation: Documented explicitly alongside the five scrubbed inherited local `DOCKER_*` variables; verified in scratch-`sshd` tests.
- **[Concurrent initial `ControlMaster=auto` startup race]** → Mitigation: Scoped as opportunistic sharing matching `Endpoint::Remote`; concurrent first opens succeed safely and subsequent streams share the established master.
- **[Remote `docker` requires `sudo` or non-standard `PATH`]** → Mitigation: Documented as a requirement with explicit preflight commands (`ssh [-p <port>] <ssh-target> docker exec -i <container> hc -V`) in `docs/remote.md` and `docs/troubleshooting.md`, keeping hc-tui zero-config.
- **[Bracketed IPv6 URI targets trigger shell globbing if unquoted in `zsh`/`bash`]** → Mitigation: Document all IPv6 examples quoted in `README.md` and `docs/remote.md`.
- **[Nested host-socket loop when container bind-mounts a local core socket]** → Mitigation: Same known limitation as `docker://`; documented in `docs/remote.md` and `docs/troubleshooting.md`.
- **[Exhaustive `match endpoint` call sites across workspace]** → Mitigation: Adding `Endpoint::SshDocker` as an enum variant ensures the Rust compiler flags every exhaustive match site during compilation.
