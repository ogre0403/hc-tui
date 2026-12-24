# Design

## Context

See `proposal.md` for motivation and `specs/ssh-control-path/spec.md` for the behavioral contract. Currently, `crates/hc-proto/src/endpoint/mod.rs` hardcodes `const CONTROL_PATH_MAX: usize = 100;` and checks only `dir.as_os_str().len() + 1 + HASH > CONTROL_PATH_MAX`, while `crates/hc-proto/src/transport/control.rs` builds `PathBuf::from(runtime).join("hc-tui-ssh")` for any non-empty `XDG_RUNTIME_DIR` (falling back to `control_parent()` when unset or empty) and creates it unconditionally via `private_dir`. Both `Remote` and `SshDocker` share `control_options` via `ssh_base_argv`.

## Goals / Non-Goals

**Goals:**
- Prevent OpenSSH `muxserver_listen` `ENAMETOOLONG` / exit 255 failures by reserving 17 bytes (`'.'` + 16 random characters) from `MAX_SOCKET_PATH` on every Unix platform (90 on Linux, 86 on macOS).
- Prevent OpenSSH `-o ControlPath=...` option-parsing failures, `%` token expansion errors, and uncontrolled `~` expansion by rejecting non-absolute, non-UTF-8, or unsafe-character control directories both in `endpoint::control_options` (pure layer) and before `mkdir` in `transport::control::control_dir_in`.
- Remain strictly composable with any `ControlPath` filename prefix (empty for `Remote`, `sd<13-base32>-` for `SshDocker`).
- Keep `docs/remote.md` and `CHANGELOG.md` accurate regarding the tighter bound and rejected control directories.

**Non-Goals:**
- Quoting or escaping `ControlPath` values containing spaces or `%%` tokens (omitting `hc-tui`'s control options is simpler, safer across OpenSSH versions, and matches existing fallback semantics when `XDG_RUNTIME_DIR` is unusable).
- Overriding a user's own `~/.ssh/config` `ControlMaster`/`ControlPath` settings when `hc-tui` omits its control options.
- Modifying `SshDocker`'s authority-namespacing format (handled in a separate change).

## Decisions

1. **Derive `CONTROL_PATH_MAX` from `MAX_SOCKET_PATH`:**
   - Define `const MUX_TEMP_SUFFIX: usize = 17;` (`'.'` + 16 random chars used by OpenSSH `muxserver_listen`) and `pub const CONTROL_PATH_MAX: usize = MAX_SOCKET_PATH.saturating_sub(MUX_TEMP_SUFFIX);` on Unix (`90` on Linux where `MAX_SOCKET_PATH == 107`, `86` on macOS where `MAX_SOCKET_PATH == 103`).
   - Check `dir.as_os_str().as_bytes().len() + 1 + prefix_len + HASH > CONTROL_PATH_MAX` (where `HASH = 40` for `%C`, and `prefix_len` is `0` for `Remote` or the exact ASCII byte length of any transport prefix such as `SshDocker`'s namespace tag).
   - *Why `as_bytes().len()` on Unix:* `sun_path` is measured in raw bytes passed to `bind(2)` (and because `is_safe_control_dir` requires valid UTF-8, `s.len() == dir.as_os_str().as_bytes().len()`).
   - *Alternative considered:* Hardcoding `86` on all Unix platforms. Rejected because `MAX_SOCKET_PATH` is already computed from `libc::sockaddr_un` in `endpoint/mod.rs`, and deriving from it automatically stays accurate on Linux (90), macOS (86), and any other Unix target.

2. **Define a shared `is_safe_control_dir(dir: &Path) -> bool` helper in `endpoint/mod.rs` (`pub(crate)`):**
   - Return `false` if `!dir.is_absolute()` (rejecting directly passed `Path::new("")`, relative paths `foo/bar`, and tilde paths `~/foo` that OpenSSH would tilde-expand past the validated bound).
   - Require valid UTF-8 via `let Some(s) = dir.to_str() else { return false; };` so every character in the path is inspected uniformly with no partial-UTF-8 bypasses for Unicode whitespace or control characters.
   - Return `false` if `s.chars().any(|c| c.is_whitespace() || c.is_control() || matches!(c, '"' | '\'' | '%'))`.
   - Call `is_safe_control_dir(dir)` inside BOTH:
     - `endpoint::control_options` (so direct callers of `Remote::argv(Some(dir))` / `SshDocker::argv(Some(dir))` are always protected), and
     - `transport::control::control_dir_in` BEFORE `private_dir(dir)` (so a non-empty relative, non-UTF-8, or unsafe-character `XDG_RUNTIME_DIR` like `XDG_RUNTIME_DIR="/tmp/my dir"` or `XDG_RUNTIME_DIR="~/run"` never creates an unused `hc-tui-ssh` directory on disk).
   - Preserve existing `control_dir_in` behavior for unset or empty `XDG_RUNTIME_DIR=""`: it still selects `control_parent().join(format!("hc-tui-ssh-{uid}"))` (and then validates that resolved path through `is_safe_control_dir`).
   - *Alternative considered:* Accepting non-UTF-8 paths with ASCII-only byte filtering. Rejected because a non-UTF-8 `OsStr` could still embed valid UTF-8 Unicode whitespace/control sequences that evade `to_str()` scanning; rejecting non-UTF-8 paths altogether keeps the contract simple, total, and testable.

3. **Platform-aware boundary and real-`sshd` verification:**
   - Update `crates/hc-proto/tests/endpoint.rs` (`remote_argv_drops_control_options_for_an_unusable_or_long_dir`) to derive exact fit/overflow lengths from `endpoint::CONTROL_PATH_MAX` (`max_dir = CONTROL_PATH_MAX - 1 - 40`: 49 bytes on Linux, 45 bytes on macOS) and assert `CONTROL_PATH_MAX == MAX_SOCKET_PATH - 17`.
   - Add unit tests in `crates/hc-proto/tests/endpoint.rs` and `crates/hc-proto/tests/endpoint_ssh_docker.rs` covering:
     - exact `CONTROL_PATH_MAX` fit and `+1` overflow (for both `Remote` and `SshDocker`, accounting for any prefix),
     - unsafe characters: space, tab, newline, Unicode whitespace (`\u{00A0}`), single quote `'`, double quote `"`, `%` (`%C`, `100%`), control chars, non-UTF-8 bytes (`OsStr::from_bytes`),
     - relative paths (`rel/dir`), `~/dir`, and directly passed empty `Path::new("")`.
   - Add transport fallback tests in `crates/hc-proto/tests/transport_ssh_docker.rs` with `XDG_RUNTIME_DIR` containing spaces, quotes, `%`, non-UTF-8 bytes, and a relative path, asserting both omitted control options and that no `hc-tui-ssh` directory is created inside those rejected paths.
   - Add isolated verification in `crates/hc-proto/tests/sshd_ssh_docker.rs` (separate fixtures with socket cleanup) confirming:
     1. At the exact `CONTROL_PATH_MAX` expanded byte length, OpenSSH actually creates a control socket file in `<runtime>/hc-tui-ssh` AND two consecutive streams reuse that master (identical `SSH_CONNECTION`), proving `muxserver_listen` succeeded rather than silently falling back.
     2. At `CONTROL_PATH_MAX + 1`, `hc-tui` omits control options (no control socket created in `<runtime>/hc-tui-ssh`) and the SSH connection still succeeds cleanly.
     3. With an `XDG_RUNTIME_DIR` containing whitespace and `%`, `hc-tui` omits control options, creates no `hc-tui-ssh` directory inside it, and the SSH connection still succeeds cleanly.

## Risks / Trade-offs

- **[Shorter max control directory length (-10 bytes on Linux, -14 bytes on macOS vs previous 100)]** → Standard runtime directories (`/run/user/<uid>/hc-tui-ssh` = 25 bytes on Linux; `/tmp/hc-tui-ssh-<uid>` = 19 bytes on macOS) still fit comfortably for both plain SSH (max 49/45 bytes) and namespaced `ssh+docker://` (max 33/29 bytes). Longer custom `XDG_RUNTIME_DIR` paths now omit `hc-tui`'s control options instead of failing with exit 255.
- **[Non-UTF-8 `XDG_RUNTIME_DIR` omits `hc-tui` control options]** → Non-UTF-8 runtime directories are rare on Linux/macOS and still connect cleanly without `hc-tui`'s `ControlMaster` options; rejecting them guarantees total character-level safety with no UTF-8 bypass edge cases.
- **[`transport::control::control_dir_in` does not know whether caller is `Remote` or `SshDocker`]** → `control_dir_in` enforces `is_safe_control_dir` (which is transport-independent), while `control_options` enforces the exact transport-specific length bound (accounting for any filename prefix).
