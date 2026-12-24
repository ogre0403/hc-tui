# Proposal

## Why

On macOS CI, `TestDir::new(...)` resolves under `$TMPDIR` (`/var/folders/.../T/...`), making `$XDG_RUNTIME_DIR/hc-tui-ssh/%C` ~117 bytes when expanded and exceeding the Unix `ControlPath` length bound. As a result, the positive `ControlMaster` test in `crates/hc-proto/tests/transport_ssh_docker.rs` fails on macOS, the transport in `crates/hc-proto/tests/sshd_ssh_docker.rs` falls back out of `ControlMaster` (causing the end-to-end test to fail on its control-socket count assertions), and the world-writable negative test in `transport_ssh_docker.rs` can pass for path length rather than permissions.

## What Changes

- Switch the `XDG_RUNTIME_DIR` fixtures used by positive `ControlMaster` and permission-check tests in `crates/hc-proto/tests/transport_ssh_docker.rs` and `crates/hc-proto/tests/sshd_ssh_docker.rs` to short private directories created under `/tmp` via `TestDir::new_in(Path::new("/tmp"), ...)` with compact prefixes.
- Add upfront assertions verifying that each positive `ControlMaster` and world-writable permission-check fixture path (`<runtime>/hc-tui-ssh`) fits within the production `ControlPath` bound (by checking that `SshDocker::argv(Some(&ctrl_dir))` emits `ControlMaster=auto`), guaranteeing that fallback in the world-writable test is triggered strictly by unsafe permissions rather than path length.
- Add a matching upfront assertion on the overlong negative fixture verifying it exceeds the production `ControlPath` bound.

## Capabilities

### New Capabilities

<!-- None: this change fixes test fixtures and test preconditions only; no production behavior changes. -->

### Modified Capabilities

<!-- None: `skip_specs: true` is set in `.openspec.yaml` because no spec-level behavior changes. -->

## Impact

- Affected tests:
  - `crates/hc-proto/tests/transport_ssh_docker.rs` (`ssh_docker_argv_includes_control_master_port_and_ipv6_dest`, `ssh_docker_argv_falls_back_cleanly_when_control_dir_is_unusable`)
  - `crates/hc-proto/tests/sshd_ssh_docker.rs` (`sshd_ssh_docker_end_to_end`)
- No production code, public APIs, or external dependencies are modified.
