# Proposal

## Why

OpenSSH's `muxserver_listen` first binds a temporary socket path with a `.` plus 16-character random suffix (+17 bytes) before renaming it to the final `ControlPath`. The current hardcoded `CONTROL_PATH_MAX = 100` in `crates/hc-proto/src/endpoint/mod.rs` accepts expanded paths (such as 93 bytes on Linux or 90 bytes on macOS) whose temporary name exceeds `sockaddr_un.sun_path` (`MAX_SOCKET_PATH`: 107 on Linux, 103 on macOS), causing `ssh` to fail with exit 255 instead of falling back cleanly. In addition, a control directory containing whitespace, quotes, control characters, `%` tokens, non-UTF-8 bytes, or non-absolute/tilde-expanded paths can break `-o ControlPath=...` OpenSSH option parsing or expand unpredictably.

## What Changes

- Derive `CONTROL_PATH_MAX` from `MAX_SOCKET_PATH.saturating_sub(17)` (90 bytes on Linux, 86 bytes on macOS) in `crates/hc-proto/src/endpoint/mod.rs`, accounting for OpenSSH's 17-byte `muxserver_listen` temporary socket suffix and any transport `ControlPath` filename prefix (such as the `ssh+docker://` namespace prefix).
- Reject unsafe control directory paths in `control_options` (and before directory creation in `transport::control::control_dir_in`) by omitting `hc-tui`'s `ControlMaster`, `ControlPath`, and `ControlPersist` options whenever the directory is non-absolute (including directly passed empty paths or `~`-prefixed paths), non-UTF-8, or contains whitespace, single/double quotes, `%`, or control characters. (An empty `XDG_RUNTIME_DIR=""` continues to fall back to the default control parent directory.)
- Update exact length-boundary and unsafe-path tests across `crates/hc-proto/tests/endpoint.rs`, `crates/hc-proto/tests/endpoint_ssh_docker.rs`, and `crates/hc-proto/tests/transport_ssh_docker.rs`, and add isolated real-`sshd` verification confirming both actual master socket creation + reuse at the exact `CONTROL_PATH_MAX` boundary and clean fallback on overflow / whitespace / `%` directories.
- Update `docs/remote.md` and `CHANGELOG.md` (`Unreleased`) to document the platform-derived `ControlPath` limit and unsafe control-directory fallback rules.

## Capabilities

### New Capabilities

- `ssh-control-path`: Defines platform-derived Unix `ControlPath` length bounds (accounting for OpenSSH's 17-byte temporary bind suffix and any socket filename prefix) and control-directory option-safety sanitization with clean fallback across all SSH-based transports (`Remote` and `SshDocker`).

### Modified Capabilities

<!-- None: existing `ssh-docker-remote` fallback scenarios remain compatible and are refined by this shared transport capability without conflicting with in-flight `ssh-docker-remote` deltas. -->

## Impact

- Affected source files:
  - `crates/hc-proto/src/endpoint/mod.rs` (`CONTROL_PATH_MAX`, `control_options`, shared `is_safe_control_dir` helper)
  - `crates/hc-proto/src/transport/control.rs` (`control_dir_in` checks `is_safe_control_dir` before creating directories)
- Affected tests:
  - `crates/hc-proto/tests/endpoint.rs`
  - `crates/hc-proto/tests/endpoint_ssh_docker.rs`
  - `crates/hc-proto/tests/transport_ssh_docker.rs`
  - `crates/hc-proto/tests/sshd_ssh_docker.rs`
- Affected documentation:
  - `docs/remote.md`
  - `CHANGELOG.md` (`Unreleased`)
- No new dependencies; applies uniformly to both plain SSH (`Remote`) and `ssh+docker://` (`SshDocker`).
