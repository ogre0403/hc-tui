# Proposal

## Why

`hc-tui --remote` currently supports connecting to a remote host over SSH (`--remote <ssh-target>`) or to a local Docker container (`--remote docker://[user@]<container>`), but has no built-in way to reach a `herdr-core` (`hc`) running inside a Docker container on a remote SSH host. Users working against containerized dev environments on remote servers must either rely on local Docker SSH contexts (which bypass hc-tui's shared SSH multiplexing) or maintain fragile external wrapper scripts that easily break on multi-layer shell quoting.

## What Changes

- Add an `ssh+docker://` remote target scheme to `hc-tui --remote` with syntax `ssh+docker://[ssh_user@]ssh_host[:port]/[container_user@]<container>`.
- Add a new `Endpoint::SshDocker(SshDocker)` endpoint type in `hc-proto` that parses and validates the SSH authority (strict allowlist for usernames, host aliases/hostnames, IPv4, canonicalized bracketed IPv6, and ports `1..=65535`) and Docker container target without consulting local `DOCKER_CONTEXT` or `DOCKER_HOST`.
- Add `ssh+docker` transport execution in `hc-proto` that spawns `ssh` with hc-tui's existing non-interactive hardening, opportunistic Unix `ControlMaster=auto` connection sharing (with fallback when no usable control directory exists), and scrubbing of inherited local Docker CLI environment variables (`DOCKER_HOST`, `DOCKER_CONTEXT`, `DOCKER_CONFIG`, `DOCKER_TLS_VERIFY`, `DOCKER_CERT_PATH`) to prevent accidental `SendEnv` forwarding, running `docker exec -i [-u <container_user>] <container> hc connect '--session=<session>'` on the remote host (one POSIX shell layer on the remote host, no inner `sh -c` layer inside the container).
- Pin the first observed valid `hello.core.id` during handshake negotiation across all streams (`subscription`, `shared_rpc`, dedicated/shared `attach`) and reconnects for an `ssh+docker://` session, failing closed before any post-`hello` operation when a differing `core.id` is observed and surfacing a persistent UI drift state with restart guidance (scoped to differing core IDs; cloned/restored state sharing an identical `core.id` remains indistinguishable).
- Add `ExitKind::SshDocker` and diagnostic transport label `"ssh+docker"` while keeping raw target components out of privacy-redacted diagnostic snapshots.
- Integrate `Endpoint::SshDocker` across `hc-tui` client behaviors: isolated preferences keyed by canonical encoded `(target, session)`, `{machine}` file-link opener substitution, remote clipboard image paste, local core auto-start suppression, nesting allowance, `self_caller` suppression, and local `branch_home` suppression.
- Update CLI `--help` text and user documentation (`README.md`, `docs/remote.md`, `docs/runtime.md`, `docs/troubleshooting.md`, `docs/requirements.md`, `docs/keys.md`, and `docs/progress.md`).

## Capabilities

### New Capabilities
- `ssh-docker-remote`: Parsing, strict allowlist validation, SSH-multiplexed remote `docker exec` transport execution, differing-`core.id` drift detection and UI surfacing, diagnostics redaction, and client behavior for `ssh+docker://` `--remote` targets.

### Modified Capabilities
<!-- None; no existing specs are present under openspec/specs/. -->

## Impact

- **`crates/hc-proto`**: New endpoint module (`src/endpoint/ssh_docker.rs`), `Endpoint::SshDocker` variant, `resolve()` dispatch, and shared SSH option/quoting helpers in `src/endpoint/mod.rs`, `ssh_docker` transport handler and `ExitKind::SshDocker` in `src/transport/mod.rs`, in-negotiation `hello.core.id` pinning and mismatch error in `client`, `subscribe`, and `client::attach`, plus unit, real-shell unquoting, fake-ssh transport/client, and opt-in scratch-`sshd` integration tests.
- **`crates/hc-tui`**: `src/cli_endpoint.rs` (help text, preference keying, endpoint app wiring), event-driven persistent UI core-drift notice and endpoint status degradation (`app/runtime.rs`, `app/notices.rs`, `project.rs`), plus client behavior, idle-UI drift, CLI, nesting, core-start, and diagnostic privacy tests.
- **`docs/` & `README.md`**: Updates to `README.md`, `docs/remote.md`, `docs/runtime.md`, `docs/troubleshooting.md`, `docs/requirements.md`, `docs/keys.md`, and `docs/progress.md`.
- **External dependencies / runtime**: No new crate dependencies; uses the local `ssh` CLI and the `docker` CLI on the remote SSH host's default non-interactive `PATH` with a POSIX-compatible remote login shell.
