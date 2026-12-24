# Design

## Context

See `proposal.md` for motivation. On Unix, `transport::control::control_dir_in` appends `/hc-tui-ssh` to `$XDG_RUNTIME_DIR`, and `endpoint::control_options` omits `ControlMaster`/`ControlPath`/`ControlPersist` when the expanded `ControlPath` would exceed the socket-path bound. On macOS, `std::env::temp_dir()` (`$TMPDIR`) points to `/var/folders/<2>/<30>/T/`, so `TestDir::new(...)` produces paths ~50–60 bytes long before appending `/hc-tui-ssh/<control-socket>`. Meanwhile, `TestDir::new_in(Path::new("/tmp"), prefix)` already exists in `crates/hc-proto/tests/common/tmp.rs` specifically for tests that require short private `0o700` paths.

## Goals / Non-Goals

**Goals:**
- Guarantee that positive `ControlMaster` and world-writable permission-check fixtures in `crates/hc-proto/tests/transport_ssh_docker.rs` and `crates/hc-proto/tests/sshd_ssh_docker.rs` always fit within the production `ControlPath` bound on both Linux and macOS (with headroom for tighter `MAX_SOCKET_PATH - 17` bounds and a short transport namespace tag).
- Fail fast in tests if a fixture path ever fails to satisfy its length precondition, eliminating false positives in negative permission tests.

**Non-Goals:**
- Modifying production `control_options` bounds, `ControlPath` naming, or `transport::control` fallback logic (addressed by separate changes).
- Changing `TestDir::new` globally for tests that do not construct Unix socket paths.

## Decisions

1. **Use `TestDir::new_in(Path::new("/tmp"), <short-prefix>)` for `XDG_RUNTIME_DIR` fixtures:**
   - Use compact prefixes (`"sd"` for positive `transport_ssh_docker`, `"sdu"` for unsafe-permission `transport_ssh_docker`, `"srt"` for `sshd_ssh_docker`).
   - With a 5-digit macOS PID (max 99998) or 7-digit Linux PID and single-digit counter, `/tmp/sdu-9999999-0/hc-tui-ssh` is at most 29 bytes (27 bytes on macOS), comfortably fitting even a macOS 86-byte `ControlPath` bound with a 12-byte namespace prefix plus 40-byte `%C` (`27 + 1 + 52 = 80 <= 86`).
   - *Alternative considered:* Using `TestDir::new_in(Path::new("/tmp"), "hct-sd-bad")`. Rejected because on macOS `/tmp/hct-sd-bad-99998-0/hc-tui-ssh` is 34 bytes, which leaves no room if a namespaced `ControlPath` and `MAX_SOCKET_PATH - 17` (86 bytes) are later combined (`34 + 1 + 52 = 87 > 86`).

2. **Assert fixture path fit directly through `SshDocker::argv(Some(&ctrl_dir))`:**
   - For positive `ControlMaster` and world-writable negative fixtures, construct the target `SshDocker` endpoint and assert upfront that `sd.argv(Some(&runtime.join("hc-tui-ssh")))` contains `"ControlMaster=auto"`.
   - For the overlong negative fixture (`long_runtime`), assert upfront that `sd.argv(Some(&long_runtime.join("hc-tui-ssh")))` omits `"ControlMaster=auto"`.
   - *Rationale:* `SshDocker::argv(Some(&dir))` executes the exact production `control_options` length check without touching filesystem permissions. This avoids exporting internal constants or duplicating magic length numbers in tests, and automatically validates the fixture precondition if the production bound or `ControlPath` template changes.
   - *Alternative considered:* Hardcoding `assert!(ctrl_dir.len() + 1 + 40 <= 100)` in tests. Rejected because it would drift out of sync whenever the production bound or template changes.

## Risks / Trade-offs

- **[`/tmp` availability or permissions in unusual Unix sandboxes]** → On the supported Linux and macOS targets that run these `#![cfg(unix)]` tests, `/tmp` is assumed present and writable (matching `transport::control::control_parent()` on macOS), and `TestDir::new_in` creates an atomic `0o700` directory with PID+counter uniqueness and `Drop` cleanup.
- **[High test counter values adding 1–2 bytes]** → Each test binary runs only a few `TestDir` allocations, keeping the counter 1–2 digits, and the upfront `argv` assertion catches any unexpected overflow immediately.
