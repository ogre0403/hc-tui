# Proposal

## Why

Two test-hygiene and maintainability issues were noted in PR #175's review:

1. `arm_ssh_control_dir_cleanup` uses a process-local `OnceLock` + `atexit` check on the shared fallback directory (`$TMPDIR/hc-tui-ssh-<uid>` / `/tmp/hc-tui-ssh-<uid>`), which can still race across parallel `cargo test` binaries when `XDG_RUNTIME_DIR` is unset (one binary removing or missing cleanup for the directory another binary is actively using), and when `XDG_RUNTIME_DIR` *is* set in a developer's shell, non-re-exec SSH tests touch the user's real `$XDG_RUNTIME_DIR/hc-tui-ssh`.
2. Five `ssh+docker://` test files have grown to 550–1,614 lines (`client_ssh_docker.rs` at 1,614, `ssh_docker_endpoint.rs` at 1,122, `sshd_ssh_docker.rs` at 1,078, `endpoint_ssh_docker.rs` at 730, and `transport_ssh_docker.rs` at 550), well above the ~400-line guideline in `AGENTS.md`.

## What Changes

- Replace `arm_ssh_control_dir_cleanup()` across `hc-proto` and `hc-tui` with a per-test-binary isolated `XDG_RUNTIME_DIR` mechanism (`isolate_ssh_control_dir()` backed by a `#[doc(hidden)]` `hc_proto::transport::set_test_runtime_dir` hook and a dedicated short-name atomic `0o700` `/tmp/r<pid_b36><seq_b36>` `TestDir` with upfront `ControlPath` fit assertions), eliminating cross-process races on `$TMPDIR/hc-tui-ssh-<uid>` and avoiding writes to any real user `$XDG_RUNTIME_DIR` without introducing `unsafe std::env::set_var` data races in multithreaded test binaries.
- Audit every SSH test across `hc-proto` and `hc-tui` so isolation is initialized before every SSH transport call, preserve end-to-end process-environment `XDG_RUNTIME_DIR` testing in all `transport_ssh_docker` re-exec tests (`ARGV_CTRL_GATE`, `ARGV_FALLBACK_GATE`, and `ENV_GATE`, with `ENV_GATE` receiving its own isolated short `/tmp` `XDG_RUNTIME_DIR`) and `sshd_ssh_docker`, add a pure injectable `resolve_control_dir(env, fallback_parent, uid)` helper with unit + subprocess `TMPDIR` fallback coverage, add subprocess isolation/concurrency sentinel regression tests, and remove `arm_ssh_control_dir_cleanup()` entirely from both crates.
- Split the five large `ssh+docker://` test files into cohesive modules under ~400 lines each while preserving all integration test target names (`--test client_ssh_docker`, `--test sshd_ssh_docker`, `--test endpoint_ssh_docker`, `--test transport_ssh_docker`), full test inventories (verified via `-- --list` before/after), re-exec `--exact` paths, and all assertions.

## Capabilities

### New Capabilities

<!-- None: pure test-isolation hygiene and test-file refactoring; no production spec-level behavior changes. -->

### Modified Capabilities

<!-- None: `skip_specs: true` is set in `.openspec.yaml` because no spec-level behavior changes. -->

## Impact

- Affected `hc-proto` code & test helpers:
  - `crates/hc-proto/src/transport/{mod.rs,control.rs}` (add `#[doc(hidden)] set_test_runtime_dir` hook and pure `resolve_control_dir(env, fallback_parent, uid)` helper with unit tests; production path untouched when hook is unset)
  - `crates/hc-proto/tests/common/{tmp.rs,scratch.rs}` (replace `arm_ssh_control_dir_cleanup` with bounded short-name `isolate_ssh_control_dir` + fit assertion)
  - `crates/hc-proto/tests/common_tmp.rs` (unit tests for short-name collision retry and high-counter `ControlPath` fit)
- Affected `hc-proto` test files:
  - `crates/hc-proto/tests/{transport.rs,client_ssh.rs,client_attach_ssh.rs,client_attach_shared.rs,subscribe_ssh.rs}`
  - `crates/hc-proto/tests/client_ssh_docker.rs` → `crates/hc-proto/tests/client_ssh_docker/{main.rs,fixtures.rs,pin_handshake.rs,pin_races.rs,watcher_drift.rs}`
  - `crates/hc-proto/tests/sshd_ssh_docker.rs` → `crates/hc-proto/tests/sshd_ssh_docker/{main.rs,env.rs,end_to_end.rs,aliases_and_bounds.rs}`
  - `crates/hc-proto/tests/endpoint_ssh_docker.rs` → `crates/hc-proto/tests/endpoint_ssh_docker/{main.rs,parse.rs,argv_control.rs,pin_and_shell.rs}`
  - `crates/hc-proto/tests/transport_ssh_docker.rs` → `crates/hc-proto/tests/transport_ssh_docker/{main.rs,fixtures.rs,argv_and_env.rs,lifecycle.rs}`
- Affected `hc-tui` test helpers & test files:
  - `crates/hc-tui/src/test_support.rs` (atomic `0o700` `TestDir::new_in` on Unix, `TestDir::cleanup`, replace `arm_ssh_control_dir_cleanup` with bounded short-name `isolate_ssh_control_dir` + fit assertion)
  - `crates/hc-tui/src/app/mod_tests/remote_children.rs`
  - `crates/hc-tui/src/app/mod_tests/mod.rs` and `crates/hc-tui/src/app/mod_tests/ssh_docker_endpoint.rs` → `{ssh_docker_endpoint.rs,ssh_docker_drift_wake.rs,ssh_docker_drift_policy.rs,ssh_docker_drift_notice.rs}`
- No production behavior, public documented APIs, or external dependencies change.
