# Tasks

## 1. Fix `transport_ssh_docker` ControlMaster fixture paths and preconditions

- [x] 1.1 Update `ssh_docker_argv_includes_control_master_port_and_ipv6_dest` in `crates/hc-proto/tests/transport_ssh_docker.rs` to allocate its `XDG_RUNTIME_DIR` with `TestDir::new_in(Path::new("/tmp"), "sd")`, assert upfront that `endpoint::ssh_docker(...).argv(Some(&runtime.join("hc-tui-ssh")))` includes `ControlMaster=auto`, and verify `cargo test -p hc-proto --test transport_ssh_docker ssh_docker_argv_includes_control_master_port_and_ipv6_dest` passes.
- [x] 1.2 Update `ssh_docker_argv_falls_back_cleanly_when_control_dir_is_unusable` in `crates/hc-proto/tests/transport_ssh_docker.rs` to assert upfront that `long_runtime.join("hc-tui-ssh")` omits `ControlMaster=auto` via `SshDocker::argv`, allocate `unsafe_runtime` with `TestDir::new_in(Path::new("/tmp"), "sdu")`, assert upfront that `unsafe_ctrl` includes `ControlMaster=auto` via `SshDocker::argv` (proving fallback is due strictly to `0o777` permissions), and verify `cargo test -p hc-proto --test transport_ssh_docker ssh_docker_argv_falls_back_cleanly_when_control_dir_is_unusable` passes.

## 2. Fix `sshd_ssh_docker` ControlMaster fixture path and precondition

- [x] 2.1 Update `sshd_ssh_docker_end_to_end` in `crates/hc-proto/tests/sshd_ssh_docker.rs` to allocate `runtime` with `TestDir::new_in(Path::new("/tmp"), "srt")`, assert upfront that `endpoint::ssh_docker(...).argv(Some(&runtime.join("hc-tui-ssh")))` includes `ControlMaster=auto`, and verify `cargo test -p hc-proto --test sshd_ssh_docker --no-run` compiles cleanly and `cargo test -p hc-proto --test sshd_ssh_docker -- --ignored --nocapture` passes when local `sshd` is available (recording explicitly in the verification summary if `sshd` is unavailable in the environment and cannot be run).

## 3. Verification

- [x] 3.1 Run the full pre-commit suite required by `AGENTS.md`: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and full workspace `cargo test`, confirming all checks pass with zero warnings.
- [ ] 3.2 Verify the focused tests (`cargo test -p hc-proto --test transport_ssh_docker` and `cargo test -p hc-proto --test sshd_ssh_docker --no-run`, plus `-- --ignored --nocapture` where `sshd` is available) on macOS (local macOS host or macOS CI workflow run) to confirm the macOS `$TMPDIR` failure is resolved.
