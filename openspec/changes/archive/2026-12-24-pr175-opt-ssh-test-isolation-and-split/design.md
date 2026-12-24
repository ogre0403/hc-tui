# Design

## Context

See `proposal.md` for motivation. Currently, `crates/hc-proto/src/transport/control.rs` reads `XDG_RUNTIME_DIR` from `crate::endpoint::env_snapshot()` (`std::env::vars_os()`) and falls back to `control_parent()` (`std::env::temp_dir()` on non-macOS, `/tmp` on macOS — not `env["TMPDIR"]`). When `XDG_RUNTIME_DIR` is unset, every parallel `cargo test` binary falls back to the same shared directory (`<fallback_parent>/hc-tui-ssh-<uid>`); nine test files call `arm_ssh_control_dir_cleanup()`, whose `if dir.exists() { return None; }` + `atexit(remove_dir)` check races across concurrent test binaries. Meanwhile, when `XDG_RUNTIME_DIR` is set in a developer's shell, non-re-exec SSH tests touch the real `$XDG_RUNTIME_DIR/hc-tui-ssh`.

Additionally, five `ssh+docker://` test files now span 550–1,614 lines.

## Goals / Non-Goals

**Goals:**
- Give every SSH test binary its own PID-unique, bounded-short, private (`0o700`) isolated runtime directory under `/tmp` with zero cross-process races, zero writes to the host's `$XDG_RUNTIME_DIR` or shared `<fallback_parent>/hc-tui-ssh-<uid>`, and zero `unsafe std::env::set_var` data races in multithreaded test processes.
- Prove isolation rigorously via sentinel-directory and concurrent-subprocess regression tests (both with `XDG_RUNTIME_DIR` set and unset), and test both pure injected fallback resolution and ambient `control_parent()` `TMPDIR` lookup.
- Guarantee the isolated runtime directory path stays well within Linux (90-byte) and macOS (86-byte) `CONTROL_PATH_MAX` bounds for both `Remote` and namespaced `SshDocker` regardless of how many other `TestDir`s were allocated earlier in the process.
- Split the five 550–1,614 line `ssh+docker://` test files into cohesive modules under ~400 lines each without breaking any `cargo test -p <pkg> --test <name>` target, re-exec `--exact` gate, or test case/assertion.

**Non-Goals:**
- Changing production `control_dir()` resolution or `ControlPath` semantics.
- Introducing a new Cargo feature flag that splits crate compilation units or doubles workspace build time.
- Wrapping dozens of individual `#[tokio::test]` functions in subprocess re-exec boilerplate.

## Decisions

1. **Isolate SSH test runtime directories via a `#[doc(hidden)]` `hc-proto` test hook (`set_test_runtime_dir`) + pure `resolve_control_dir` helper:**
   - In `crates/hc-proto/src/transport/control.rs` (re-exported on `cfg(unix)` as `#[doc(hidden)] pub use control::set_test_runtime_dir;` from `transport/mod.rs`):
     - Add `static TEST_RUNTIME_DIR: OnceLock<PathBuf> = OnceLock::new();` and `#[doc(hidden)] pub fn set_test_runtime_dir(dir: PathBuf) -> Result<(), PathBuf>`.
     - Extract a genuinely pure helper `fn resolve_control_dir(env: &Env, fallback_parent: &Path, uid: u32) -> PathBuf` that returns `PathBuf::from(runtime).join("hc-tui-ssh")` for non-empty `XDG_RUNTIME_DIR`, or `fallback_parent.join(format!("hc-tui-ssh-{uid}"))` when `XDG_RUNTIME_DIR` is unset or empty.
     - Keep `control_dir_in(env)` calling `resolve_control_dir(env, &control_parent(), unsafe { libc::getuid() })` so production's ambient `control_parent()` lookup (`std::env::temp_dir()` on non-macOS, `/tmp` on macOS) is 100% preserved.
     - In `control_dir()`: if `TEST_RUNTIME_DIR.get()` is `Some(runtime)`, construct a single-entry `Env` containing `("XDG_RUNTIME_DIR", runtime)` and call `control_dir_in(&env)` (exercising `resolve_control_dir`, `is_safe_control_dir`, and `private_dir` `0o700`); otherwise call `control_dir_in(&crate::endpoint::env_snapshot())` unchanged.
   - *Fallback test coverage:*
     - Unit-test `resolve_control_dir` directly with explicit `XDG_RUNTIME_DIR`, unset `XDG_RUNTIME_DIR`, empty `XDG_RUNTIME_DIR=""`, and a non-default injected `fallback_parent`.
     - Add an isolated subprocess test (in `crates/hc-proto/tests/transport.rs`, without calling `isolate_ssh_control_dir()`) that unsets `XDG_RUNTIME_DIR` and sets a non-default `TMPDIR` (on non-macOS) to verify ambient `control_parent()` resolves `<TMPDIR>/hc-tui-ssh-<uid>` (and on macOS verifies `control_parent()` stays `/tmp` without touching or mutating any shared `/tmp/hc-tui-ssh-<uid>` directory).
   - *Why `#[doc(hidden)]` hook over `std::env::set_var` or universal re-exec:*
     - `std::env::set_var` is `unsafe` UB in multithreaded Rust 2024 test binaries.
     - Subprocess re-exec for all ~35+ SSH tests across 9 files doubles declarations and degrades `cargo test <filter>` ergonomics; re-exec is kept strictly for tests verifying real process-env `XDG_RUNTIME_DIR` / `TMPDIR` handling.
     - `hc-proto` already uses `#[doc(hidden)]` test seams in 13 places. Production code never calls `set_test_runtime_dir`.

2. **Dedicated bounded short-name allocator in `isolate_ssh_control_dir()` + upfront fit assertion:**
   - Replace `arm_ssh_control_dir_cleanup()` in `crates/hc-proto/tests/common/tmp.rs` (re-exported by `scratch.rs`) and `crates/hc-tui/src/test_support.rs` with `pub fn isolate_ssh_control_dir() -> &'static Path`:
     - Do **not** share `TestDir`'s process-wide `NEXT` counter (which can grow to 4–5 digits in large test binaries like `hc-tui` lib tests and push `/tmp/r-<pid>-<n>/hc-tui-ssh` past macOS's 86-byte `CONTROL_PATH_MAX` for namespaced `SshDocker`).
     - Instead, allocate under `/tmp` via a dedicated atomic `0o700` helper `TestDir::new_short_in(parent, prefix)` (or `create_short_runtime_dir(parent)` for unit testability) that formats `<prefix><pid_base36><seq_base36>` using lowercase base-36 (`0-9a-z`, safe on case-insensitive macOS APFS) with a dedicated local `seq` starting at `0` (incremented only on `AlreadyExists` collision in `parent`, capped at a strict retry bound so it fails loudly rather than silently producing an overlong path):
       - Max macOS PID `99998` → `"255q"` (4 chars); `seq = 0` → `"0"` (1 char) ⇒ `/tmp/r255q0/hc-tui-ssh` = **22 bytes** (`22 + 57 = 79 <= 86` on macOS, 7 bytes spare even for namespaced `SshDocker`!).
       - Max 32-bit Linux PID `4194304` → `"2hw00"` (5 chars); `seq = 0` → `"0"` ⇒ `/tmp/r2hw000/hc-tui-ssh` = **23 bytes** (`23 + 57 = 80 <= 90` on Linux, 10 bytes spare!).
       - Even after 1,000 collisions in `/tmp`, `seq` in base-36 is only 2 chars (`"rs"`), keeping `/tmp/r255qrs/hc-tui-ssh` = 23 bytes (`23 + 57 = 80 <= 86`!).
     - Assert **upfront** inside `isolate_ssh_control_dir()` that both `Remote::argv(Some(&ctrl))` and `SshDocker::argv(Some(&ctrl))` emit `"ControlMaster=auto"` (where `ctrl = dir.join("hc-tui-ssh")`), failing fast if the path ever exceeds the production bound instead of silently disabling multiplexing.
     - Register `dir.path().to_path_buf()` via `hc_proto::transport::set_test_runtime_dir(...)` and arm `libc::atexit` to call `dir.cleanup()`, removing **only** that test binary's own unique directory (honoring `HC_TUI_KEEP_TEST_DIRS`).
     - Upgrade `crates/hc-tui/src/test_support.rs`'s `TestDir::new_in` to create directories atomically with mode `0o700` on Unix (`DirBuilderExt::mode(0o700)`) and add `TestDir::cleanup(&self)`.
   - *Re-exec coexistence in `transport_ssh_docker`:*
     - In `transport_ssh_docker`'s `fixtures()`, skip `isolate_ssh_control_dir()` for **all three** re-exec gates (`ARGV_CTRL_GATE`, `ARGV_FALLBACK_GATE`, AND `ENV_GATE`), and pass a short `/tmp` `TestDir` as `XDG_RUNTIME_DIR` to `ENV_GATE`'s `run_reexec` so every re-exec child exercises real `env_snapshot()` `XDG_RUNTIME_DIR` with zero redundant directories and zero hook override.
   - *Comprehensive call-site audit & sentinel/concurrency regression tests:*
     - Audit every test in `crates/hc-proto/tests/` and `crates/hc-tui/` that opens an `Endpoint::Remote` or `Endpoint::SshDocker` transport so `isolate_ssh_control_dir()` (or explicit subprocess `XDG_RUNTIME_DIR`) is always initialized before any SSH transport call.
     - Add isolated subprocess regression tests (in `crates/hc-proto/tests/transport.rs`) covering:
       1. `XDG_RUNTIME_DIR` set to a fresh empty sentinel directory → child uses its own `/tmp/r...` dir and leaves sentinel `XDG_RUNTIME_DIR` completely untouched (`hc-tui-ssh` absent).
       2. `XDG_RUNTIME_DIR` unset + `TMPDIR` set to a fresh empty sentinel directory → on non-macOS, sentinel `TMPDIR/hc-tui-ssh-<uid>` is never created; on all Unix (including macOS, without touching any real `/tmp/hc-tui-ssh-<uid>`), child's `ControlPath` is strictly inside its own isolated dir (`!= /tmp/hc-tui-ssh-<uid>`).
       3. Two concurrent re-exec children (with `XDG_RUNTIME_DIR` unset + fresh sentinel `TMPDIR`) report **distinct** isolated control directories, neither fails while the other exits, both clean up their own directories on exit, and neither touches the sentinel directory.
     - Add unit tests in `crates/hc-proto/tests/common_tmp.rs` (and `hc-tui` `test_support`) verifying short-name collision retries (`AlreadyExists` advances `seq` atomically with `0o700`) and verifying `SshDocker::argv` / `Remote::argv` fit even at high retry counters (e.g., `seq = 1000`).

3. **Split the five oversized `ssh+docker://` test files following existing Cargo and repo conventions:**
   - Convert the four `hc-proto` integration tests into directory-backed Cargo integration tests `tests/<name>/main.rs` + submodules (preserving exact `--test <name>` targets and single link units):
     - `tests/client_ssh_docker/` (from 1,614 lines): `main.rs`, `fixtures.rs`, `pin_handshake.rs`, `pin_races.rs`, `watcher_drift.rs` (each < 400 lines).
     - `tests/sshd_ssh_docker/` (from 1,078 lines): `main.rs`, `env.rs`, `end_to_end.rs`, `aliases_and_bounds.rs` (each < 400 lines); update `--exact` re-exec names to `"end_to_end::sshd_ssh_docker_inner"`, `"aliases_and_bounds::sshd_ssh_docker_aliases_inner"`, `"aliases_and_bounds::sshd_ssh_docker_bounds_inner"`.
     - `tests/endpoint_ssh_docker/` (from 730 lines): `main.rs`, `parse.rs`, `argv_control.rs`, `pin_and_shell.rs` (each < 400 lines).
     - `tests/transport_ssh_docker/` (from 550 lines): `main.rs`, `fixtures.rs`, `argv_and_env.rs`, `lifecycle.rs` (each < 400 lines); update `--exact` re-exec names to `"argv_and_env::ssh_docker_argv_ctrl_inner"`, `"argv_and_env::ssh_docker_argv_fallback_inner"`, `"argv_and_env::ssh_docker_env_inner"`.
   - Split `crates/hc-tui/src/app/mod_tests/ssh_docker_endpoint.rs` (1,122 lines) into sibling modules registered in `crates/hc-tui/src/app/mod_tests/mod.rs`:
     - `ssh_docker_endpoint.rs`, `ssh_docker_drift_wake.rs`, `ssh_docker_drift_policy.rs`, `ssh_docker_drift_notice.rs` (each < 400 lines).
   - Verify every split by comparing the full `cargo test ... -- --list` test-name inventory before and after (accounting for module prefixes) and running every re-exec parent test so each gated inner test executes and passes its `1 passed` check.

## Risks / Trade-offs

- **[Re-exec `--exact` test names changing when moving functions into submodules]** → Update all `run_reexec` / `Command::new(current_exe)` `--exact` strings in `transport_ssh_docker` and `sshd_ssh_docker` and verify each parent test runs its gated inner test (`1 passed`).
- **[`#[doc(hidden)]` hook visible to downstream crates if they guess the path]** → Follows `hc-proto`'s existing convention (13 `#[doc(hidden)]` seams); `OnceLock`-bounded, safe, and never invoked by production code.
- **[Collisions in `/tmp` under extreme load]** → Base-36 encoding keeps paths compact even through thousands of collisions, and both the retry cap and upfront `SshDocker::argv` / `Remote::argv` fit assertion fail loudly instead of silently disabling `ControlMaster`.
- **[Submodule line counts creeping past 400 lines]** → Keep every newly split file under ~400 lines (target ~150–370 lines) and verify with `wc -l`.
