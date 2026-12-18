# Tasks

## 1. Endpoint Resolution and Validation (`hc-proto`)

- [x] 1.1 Split `crates/hc-proto/src/endpoint.rs` into `endpoint/mod.rs` and `endpoint/docker.rs` (keeping each file under 400 lines), add `Docker { container, user, session }` plus `Endpoint::Docker(Docker)` with `docker://[user@]<container>` parsing in `endpoint::resolve`, and update existing exhaustive `Endpoint` matches (including `crates/hc-proto/tests/endpoint.rs`); verify `cargo test -p hc-proto --test endpoint` passes.
- [x] 1.2 Implement `Docker::argv`, `Docker::display_target`, and allowlist validation (`container`: `[a-zA-Z0-9][a-zA-Z0-9_.-]*`; `user`: `<seg>` or `<seg>:<seg>` with `[a-zA-Z0-9_][a-zA-Z0-9_.-]*`; passing `--session <session>` unquoted), and add unit tests in a new `crates/hc-proto/tests/endpoint_docker.rs` file covering `docker://dev-box`, `docker://alice@dev-box`, `docker://1000:1000@dev-box`, session spacing/apostrophes without shell quoting, ignored `HC_SOCKET`/`XDG_RUNTIME_DIR`, and rejected targets (`docker://`, `docker://alice@`, `docker://dev:box`, `docker://alice@bob@dev-box`, `docker://my/dev-box`, leading `-`, whitespace/control chars).

## 2. Docker Exec Pipe Transport (`hc-proto`)

- [x] 2.1 Extract child-process stdio pipe management (`PipeChild`, `Guard`, `Closed`, bounded 8 KB stderr tail, close/EOF timeouts, `Drop` reaper, and parameterized exit-error prefix) from `crates/hc-proto/src/transport/mod.rs` into `crates/hc-proto/src/transport/child.rs` (keeping each file under 400 lines); verify `cargo test -p hc-proto --test transport` passes.
- [x] 2.2 Wire `Endpoint::Docker` in `transport::connect` to spawn `docker` (overridable in tests via the program-override parameter) with `Docker::argv`, `stdin/stdout/stderr` piped, and `kill_on_drop(true)`, and add tests in a new `crates/hc-proto/tests/transport_docker.rs` file using fake `docker` scripts covering argv verification, echo pipe round-trip, nonzero exit + stderr tail (`docker exec on <container> exited with ...`), >8 KB stderr flood tail bounding, stdin EOF close, close-timeout kill/drop reaping, and missing `docker` binary spawn error.
- [x] 2.3 Add end-to-end `hc-proto` tests over `Endpoint::Docker` in a new `crates/hc-proto/tests/client_docker.rs` file verifying framed-mode `Client` RPC, `AttachConn` shared channel multiplexing/reuse and reconnect, and plain-mode `Subscription` (`events.subscribe` + event delivery) over fake `docker` scripts.

## 3. Client Integration (`hc-tui`)

- [x] 3.1 Split endpoint/help helpers out of `crates/hc-tui/src/cli.rs` into a sibling module (keeping every module under 400 lines) and update `Endpoint` match sites in `cli`, `crates/hc-tui/src/core_start.rs`, `crates/hc-tui/src/nesting.rs`, and `crates/hc-tui/src/diag/snapshot.rs` so `Endpoint::Docker` skips `self_caller`/`nesting::check` and `core_start::kick`, sets `branch_home` to `None`, enables `image_paste_remote`, keys preferences and `remote_core_target` with `"docker://[user@]<container>"`, and records `"docker"` in diagnostics.
- [x] 3.2 Add unit and integration tests for `Endpoint::Docker` in `crates/hc-tui/src/cli_tests.rs` (or a sibling `cli_docker_tests.rs`), `crates/hc-tui/src/core_start.rs`, `crates/hc-tui/src/nesting.rs`, a new `crates/hc-tui/src/app/mod_tests/docker_endpoint.rs` sibling test module (without growing `file_preview.rs`), and `crates/hc-tui/tests/diag_privacy.rs` verifying caller isolation, no local/container core auto-start, `branch_home` suppression, actual `terminal.put` and chunked (`put_begin`/`put_chunk`/`put_finish`) clipboard image uploads, `{machine}` expansion (`docker://...` for primary panes vs linked machine precedence for `machine/tN`), distinct preferences keys vs SSH hosts of the same name, and container/user redaction in diagnostic snapshots.

## 4. Help Text and Documentation

- [x] 4.1 Update `help_text()` in `hc-tui` and `--remote` documentation in `docs/remote.md`, `docs/troubleshooting.md`, `docs/runtime.md`, and `docs/requirements.md` to document `docker://[user@]<container>`, non-TTY `docker exec -i`, Docker CLI daemon/context prerequisites, container `PATH` expectations for `hc`, manual core startup inside containers, the bind-mounted host-socket nesting limitation (workaround: detach first or use a separate `--session`), and `endpoints[].transport` values (`local`, `remote`, `docker`); verify `cargo test` passes including help-text assertions.

## 5. Verification

- [x] 5.1 Run full repository checks (`cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test`) and verify all checks exit zero with no warnings or failures.
