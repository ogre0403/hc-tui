# Design

## Context

`hc-tui` connects to a primary `hc` core via `hc_proto::endpoint::Endpoint` (`Local` Unix socket or `Remote` SSH pipe) and `hc_proto::transport::connect`. Remote connections run `hc connect --session <name>` on the target and speak JSON-RPC and framed-mode attach multiplexing over stdin/stdout pipes. Because `hc` inside a container speaks the exact same `hc connect` protocol, spawning `docker exec -i` acts as a drop-in pipe transport without direct Docker Engine socket/TCP access from `hc-tui` or an SSH server in the container (the spawned `docker` CLI handles daemon communication using the user's configured Docker context).

See `proposal.md` for motivation and `specs/docker-exec-remote/spec.md` for normative behavior.

## Goals / Non-Goals

**Goals:**
- Support `--remote docker://[user@]<container>` using `docker exec -i [-u <user>] <container> hc connect --session <session>`.
- Reuse the existing child-process stdio transport machinery (8 KB stderr tail, close/EOF timeouts, drop reaping) across SSH and Docker exec without breaking existing `Endpoint::Remote(Remote)` callers and tests.
- Ensure `hc-tui` treats `Endpoint::Docker` consistently as a remote core (no local core start, no nesting collision, no host `$HOME` branch assumptions, `terminal.put` image uploads, isolated preferences, redacted diagnostics).
- Keep all edited Rust modules under the ~400-line file-size convention.

**Non-Goals:**
- Direct Docker Engine socket (`/var/run/docker.sock`) or Docker HTTP/TCP API calls from `hc-tui` itself (the spawned `docker` CLI handles daemon communication via the user's configured Docker context).
- Auto-starting `hc server start` inside containers.
- Multiplexing multiple `docker exec` streams over a single control socket (unlike SSH `ControlMaster`); local `docker exec` has negligible per-stream spawn cost.
- Wrapping `hc connect` in a login shell (`sh -lc`); `hc` is invoked directly and must be on the container's `PATH`.
- Supporting other container runtimes (e.g. `podman://`) or adding a separate CLI flag alongside `--remote`.

## Decisions

### 1. Add `Endpoint::Docker(Docker)` rather than mutating `Remote`
- **Choice**: Add a third variant `Endpoint::Docker(Docker)` with fields `container: String`, `user: Option<String>`, and `session: String` (plus convenience methods on `Endpoint` such as `is_remote()`, `remote_target()`, `diag_transport()`).
- **Rationale**: Preserves existing `Endpoint::Remote(Remote { target, session })` struct shape while making every `Endpoint` match site in `hc-proto` and `hc-tui` explicitly account for Docker (including updating existing exhaustive matches such as `crates/hc-proto/tests/endpoint.rs`).
- **Alternative**: Turning `Remote` into a struct with `kind: RemoteKind` — rejected because it causes unnecessary churn across existing SSH unit/integration tests.
- **File split**: `crates/hc-proto/src/endpoint.rs` (361 lines), `crates/hc-tui/src/cli.rs` (398 lines), `crates/hc-proto/tests/endpoint.rs` (424 lines), and `crates/hc-proto/tests/transport.rs` (451 lines) are near or above the 400-line convention. Extract `endpoint/docker.rs`, `transport/child.rs`, a `cli` helper submodule (e.g. `cli_endpoint.rs` or `cli_help.rs`), and new sibling test files (`endpoint_docker.rs`, `transport_docker.rs`) instead of growing existing files past 400 lines.

### 2. Parse `docker://[user@]<container>` with strict allowlist validation and no shell quoting
- **Choice**: In `endpoint::resolve`, match `target.strip_prefix("docker://")` before falling back to SSH `Remote`. Split the remainder on `split_once('@')`: if present, validate `user` and `container`; otherwise validate `container`. Enforce an explicit allowlist: `container` must match `[a-zA-Z0-9][a-zA-Z0-9_.-]*` (covering Docker container names and hex IDs), and `user` must match `<seg>` or `<seg>:<seg>` where `<seg>` matches `[a-zA-Z0-9_][a-zA-Z0-9_.-]*` (covering usernames and `uid:gid`). Reject anything else (empty values, leading `-`, `@`, `/`, container `:`, whitespace, control chars) with a usage error.
- **Rationale**: `ssh://` is already a valid SSH target form, so `docker://` cannot collide with valid SSH aliases; Docker container names and user/group specs fit cleanly into strict allowlists, rejecting ambiguous or malformed strings like `alice@bob@dev-box`, `dev:box`, and `my/dev-box`. Because `docker exec` executes `hc` directly (no `sh -c`), `Docker::argv` passes `--session` and `self.session` as separate `OsString` arguments **without** `shell_quote`.
- **Alternative**: Blacklist-only character checks (`!` whitespace, `!` `-`, etc.) or `sh -lc "hc connect ..."` — rejected because a blacklist misses invalid container characters like `:` (`dev:box`) and login shell startup files (`.profile`, MOTD) can emit bytes to stdout and corrupt the JSON-RPC/framed stream.

### 3. Extract a shared `PipeChild` transport helper from `Ssh`
- **Choice**: Split `crates/hc-proto/src/transport/mod.rs` (currently 385 lines) by moving child-process stdin/stdout/stderr handling (`PipeChild`, `Guard`, `Closed`, `STDERR_TAIL`, `CLOSE_TIMEOUT`, `EOF_EXIT_GRACE`, `STDERR_DRAIN`, `Drop` reaper) into `transport/child.rs`. Parameterize the exit-error label (`"ssh to {target}"` vs `"docker exec on {container}"`).
- **Rationale**: SSH and Docker exec share identical pipe framing, bounded stderr draining, EOF error reporting, and zombie-reaping requirements. Keep `transport::connect` accepting an optional program override (renaming/clarifying the parameter doc or keeping `program_override: Option<&OsStr>` compatible with existing `ssh_program` callers) so tests can inject fake `docker` scripts the same way fake `ssh` scripts are tested.

### 4. Client behavior and `remote_core_target`
- **Choice**:
  - `cli::self_caller` / `nesting::check`: returns `None` for `Endpoint::Docker`.
  - `core_start::kick`: returns `None` for `Endpoint::Docker`.
  - `cli::run`: sets `branch_home` to `None`, `image_paste_remote` to `true`, preferences key via `with_remote_endpoint(env, &docker.display_target(), &docker.session)` (where `display_target()` is `"docker://[user@]<container>"`), and `remote_core_target` to `Some(docker.display_target())`. For secondary machines linked via `hc machine add`, `file_preview_actions.rs` preserves `machine.or(self.remote_core_target.as_deref())` so the linked machine identifier takes precedence over the primary Docker target.
  - `diag::snapshot`: maps `Endpoint::Docker(_)` to `"docker"` so container names and user names never enter diagnostic JSON.
- **Rationale**: Using the full `"docker://[user@]<container>"` string for both preferences hashing and `{machine}` in `ui.file_link_opener` prevents preference collisions with SSH hosts of the same name and lets custom external file-opener wrappers distinguish Docker targets from SSH targets or `"local"`.

## Risks / Trade-offs

- **`hc` missing from container's default `PATH` or Docker daemon unreachable** -> `docker exec` fails immediately (e.g., exit 125/126/127 or daemon/context connection error); `stderr_tail` surfaces Docker's exact error message to the user, and `docs/remote.md` + `docs/troubleshooting.md` will document the active Docker CLI daemon/context prerequisite and placing `hc` in standard `PATH` (e.g., `/usr/local/bin/hc`).
- **Three concurrent `docker exec` child processes per client (`subscribe`, `shared_rpc`, `attach_mux`)** -> Slightly higher process count than a multiplexed socket, but local `docker exec` has low startup overhead and preserves exact stream isolation and reconnect semantics with SSH `Remote`.
- **Host core socket bind-mounted into a container** -> Skipping `self_caller` / `nesting::check` for `Endpoint::Docker` mirrors `Endpoint::Remote`: if `hc-tui` runs inside a host `hc` terminal and connects via `docker exec` to a container whose bind-mounted socket points back to that same host core, `hc-tui` cannot detect the loop from `HC_TERMINAL_SOCKET` alone without probing inside the container. Document this limitation in `docs/troubleshooting.md` / `docs/remote.md` with the workaround: detach from the outer client first (`Ctrl+B q`), or run a separate `--session` / socket inside the container.
- **Malformed or non-alphanumeric container names** -> Strict allowlist (`[a-zA-Z0-9][a-zA-Z0-9_.-]*`) matches Docker's container naming rules and hex IDs while rejecting `:` (`dev:box`), `@`, `/`, leading `-`, whitespace, and control chars.
