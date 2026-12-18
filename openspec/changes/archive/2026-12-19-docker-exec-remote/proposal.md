# Proposal

## Why

Users running `hc` and coding agents inside Docker containers currently cannot attach `hc-tui` without directly exposing a Docker Engine socket/TCP endpoint to `hc-tui` or running an SSH server inside the container. Extending `--remote` to support `docker://[user@]<container>` spawns the local `docker` CLI (`docker exec -i`) to bridge `hc-tui` to the containerized `hc` over standard I/O pipes, matching the existing SSH transport model while relying on the user's configured Docker CLI context for daemon access.

## What Changes

- Extend `--remote <TARGET>` resolution in `hc-proto` to recognize the `docker://[user@]<container>` scheme in addition to SSH targets.
- Add a Docker exec transport backend in `hc-proto` that spawns `docker exec -i [-u <user>] <container> hc connect --session <session>` directly (no `-t` PTY allocation and no shell wrapper).
- Share child-process pipe lifecycle management (stdin/stdout codec halves, bounded 8 KB stderr diagnostic tail, graceful EOF close, timeout kill, and drop reaping) between the SSH and Docker exec backends.
- Integrate the Docker endpoint in `hc-tui` as a remote core: skip local `self_caller` nesting checks and `core_start::kick` auto-start, disable host `$HOME` branch probing, enable remote clipboard image upload via `terminal.put` / `put_chunks`, isolate per-endpoint preferences by full `docker://...` target + session, preserve the full `docker://...` target for `{machine}` in `ui.file_link_opener`, and report `"docker"` (without container names) in diagnostic snapshots.
- Update CLI `--help` text and documentation (`docs/remote.md`, `docs/troubleshooting.md`, `docs/runtime.md`, `docs/requirements.md`, including Docker CLI daemon/context prerequisites and `endpoints[].transport = "docker"`), and add unit/integration tests using fake `docker` scripts.

## Capabilities

### New Capabilities
- `docker-exec-remote`: Connecting `hc-tui` to an `hc` session inside a local container via `--remote docker://[user@]<container>` over `docker exec -i`, including target validation, pipe transport lifecycle, and remote-core client behavior.

### Modified Capabilities
<!-- No existing specs exist under openspec/specs/. -->

## Impact

- `crates/hc-proto`: `endpoint` resolution and validation, `transport` child-process pipe backend and error formatting, and `connect` / `Client` / `AttachConn` / `Subscription` / `Watcher` transport wiring.
- `crates/hc-tui`: `cli` endpoint handling (`self_caller`, `preferences`, `branch_home`, `image_paste_context`, `remote_core_target`, `help_text`), `core_start`, `nesting`, and `diag/snapshot.rs`.
- `docs`: `docs/remote.md`, `docs/troubleshooting.md`, `docs/runtime.md`, and `docs/requirements.md` where `--remote` transports are documented.
- `hc-tui` itself does not connect directly to a Docker Engine socket or TCP API, though the spawned `docker` CLI still requires access to the Docker daemon configured in the user's active Docker CLI context (whether local socket or remote context).
