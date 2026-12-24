# Design

## Context

See `proposal.md` for motivation and `specs/ssh-docker-remote/spec.md` for the behavioral contract. Currently `crates/hc-proto/src/endpoint/mod.rs` provides `control_options(dir: Option<&Path>)` and `ssh_base_argv(control_dir: Option<&Path>)`, which both `Remote::argv` and `SshDocker::argv` call, hardcoding `ControlPath=<dir>/%C` and checking `dir.len() + 1 + 40 <= CONTROL_PATH_MAX`.

## Goals / Non-Goals

**Goals:**
- Isolate `ssh+docker://` `ControlMaster` sockets from plain SSH (`Remote`) sockets and across distinct `ssh+docker://` canonical SSH authorities (including `~/.ssh/config` aliases resolving to the same `(host, port, user)` with distinct `SetEnv DOCKER_CONTEXT`), using a collision-resistant cryptographic digest with well-characterized collision probability.
- Preserve `ControlMaster` multiplexing across streams targeting the same canonical SSH authority (including different containers on the same host and equivalent IPv6 spellings like `[0:0::1]` vs `[::1]`) and retain `%C` so changes to resolved `(local_host, remote_host, port, user)` in `~/.ssh/config` never reuse a stale master.
- Keep `ControlPath` compact enough to fit Linux and macOS socket-path budgets even under a tightened `MAX_SOCKET_PATH - 17` bound, using a maintained cryptographic digest crate (`sha2`) and keeping `ssh_docker.rs` under the ~400-line file-size limit.
- Keep user-facing documentation (`docs/remote.md`, `CHANGELOG.md`) aligned with the new `ControlPath` behavior and limitations.

**Non-Goals:**
- Changing plain `Remote` (`ssh <target>`) `ControlPath=<dir>/%C` naming.
- Changing `CONTROL_PATH_MAX` itself or adding control-directory whitespace/`%` rejection (handled by a separate change).
- Parsing `~/.ssh/config` to inspect `SetEnv` directives or invalidating an active master when a user edits `SetEnv` on the *same* alias without changing resolved `(host, port, user)`.

## Decisions

1. **Use `ControlPath=<dir>/sd<13-base32>-%C` derived from 64-bit truncated SHA-256 via `sha2`:**
   - Add `sha2 = { version = "0.10", default-features = false }` to `crates/hc-proto/Cargo.toml` and place the authority-tag helper in a dedicated `crates/hc-proto/src/endpoint/control_tag.rs` module (keeping `ssh_docker.rs`, already ~376 lines, under the ~400-line guideline in `AGENTS.md`).
   - Hash `b"ssh+docker\0"` followed by the canonical authority bytes from `SshDocker::write_authority` (`[ssh_user@]<canonical_ssh_host>[:ssh_port]`) with `sha2::Sha256` (deterministic across processes, platforms, and Rust versions).
   - Encode the first 8 bytes (64 bits) of the SHA-256 digest using unpadded lowercase RFC 4648 base32 (`a-z2-7`) to produce a fixed 13-character tag (`13 * 5 = 65` bits; the final 4 bits of byte 7 occupy the high 4 bits of the 13th character with a zero low bit).
   - Format the filename prefix as `sd<13-base32>-` (16 ASCII bytes), yielding `ControlPath=<dir>/sd<13-base32>-%C` (56 expanded filename bytes; `dir.len() + 1 + 56` total bytes).
   - *Why `sha2` (64-bit) + lowercase base32 over 32-bit FNV, raw hex, or handwritten SHA-256:*
     - A 32-bit non-cryptographic hash like FNV-1a has trivial collisions (e.g., `alias-93151` and `alias-94659` collide under 32-bit folded FNV-1a). A 64-bit SHA-256 truncation is cryptographically collision-resistant with ~2^-64 per-pair collision probability (birthday bound ~2^32 distinct aliases), making accidental collisions across realistic SSH configs effectively impossible.
     - Using the maintained RustCrypto `sha2` crate avoids rolling bespoke cryptographic code and keeps `control_tag.rs` tiny and easy to audit.
     - Lowercase RFC 4648 base32 packs 64 bits into 13 chars (vs 16 chars for hex), saving 3 precious `sun_path` bytes while remaining 100% safe on case-insensitive macOS APFS and containing no `%`, whitespace, quotes, or `/`.
     - The `sd` prefix guarantees strict disjointness from plain SSH's 40-hex `%C` filename (`s` is not hex, and length is 56 vs 40).
     - Retaining `%C` preserves OpenSSH's resolution-level isolation if an alias's `HostName`, `Port`, or `User` changes while an older `ControlPersist=600` master is still running.
   - *Length budget check:* Total expanded path is `dir.len() + 57`.
     - On Linux with `/run/user/1000/hc-tui-ssh` (25 bytes): `25 + 57 = 82` bytes (fits current 100-byte bound and tightened 90-byte bound with 8 bytes headroom; even a 10-digit UID `/run/user/4294967295/hc-tui-ssh` = 31 bytes fits `31 + 57 = 88 <= 90`).
     - On macOS with `/tmp/hc-tui-ssh-501` (19 bytes): `19 + 57 = 76` bytes (fits current 100-byte bound and tightened 86-byte bound with 10 bytes headroom). Short `/tmp/sdu-99998-0/hc-tui-ssh` test fixtures (27 bytes) fit `27 + 57 = 84 <= 86`.
   - *Excluded from hash input:* `container`, `container_user`, and `session`, because containers on the same SSH authority share the same SSH login and `SetEnv` environment and should share one `ControlMaster`.
   - *Alternative considered:* Omitting `%C` and using a longer authority-only hash (`sd-<32-hex>`). Rejected because editing `HostName`/`Port`/`User` under an existing alias in `~/.ssh/config` while a persisted master is alive would route new streams to the stale master.
   - *Alternative considered:* Handwriting SHA-256 to avoid a dependency. Rejected because the project permits maintained build-time dependencies, and avoiding bespoke cryptography is safer and cleaner than maintaining a custom SHA-256 implementation.

2. **Generalize `control_options` and `ssh_base_argv` with an optional filename prefix:**
   - Update `control_options(dir: Option<&Path>, prefix: Option<&str>)` and `ssh_base_argv(control_dir: Option<&Path>, control_prefix: Option<&str>)` in `crates/hc-proto/src/endpoint/mod.rs`:
     - `Remote::argv` passes `None` → `ControlPath=<dir>/%C`, checked against `dir.len() + 1 + HASH <= CONTROL_PATH_MAX`.
     - `SshDocker::argv` passes `Some(&self.control_path_prefix())` → `ControlPath=<dir>/sd<13-base32>-%C`, checked against `dir.len() + 1 + prefix.len() + HASH <= CONTROL_PATH_MAX`.

3. **Isolated real-`sshd` regression test in `crates/hc-proto/tests/sshd_ssh_docker.rs`:**
   - Run the two-alias `SetEnv DOCKER_CONTEXT` regression test in its own isolated fixture (`XDG_RUNTIME_DIR` under `/tmp` with a short prefix, dedicated `ssh_config` containing `Host alias-ctx-a` and `Host alias-ctx-b` both resolving to `HostName 127.0.0.1`, `Port <sshd.port>`, `User <current_user>` with `SetEnv DOCKER_CONTEXT=ctx-a` and `SetEnv DOCKER_CONTEXT=ctx-b`), or clean up its sockets before any subsequent assertions — isolating it in its own `#[test] #[ignore]` entry point (or dedicated `XDG_RUNTIME_DIR` fixture) guarantees zero interference with existing socket-count and recovery assertions in `sshd_ssh_docker_end_to_end`.
   - Have the stub `docker` return a context-specific `hello.core.id` (`sshd-core-ctx-a` / `sshd-core-ctx-b`) when `DOCKER_CONTEXT` is `ctx-a`/`ctx-b`, connect via `ssh+docker://alias-ctx-b/dev-box` while `alias-ctx-a`'s persistent master is STILL ACTIVE, and assert distinct control sockets, distinct `SSH_CONNECTION` values, distinct remote `DOCKER_CONTEXT` and `core.id` values, and per-alias master reuse on subsequent streams.
   - Shut down all persisted control sockets in that fixture's control dir before `TestDir` drops.

4. **Documentation updates (`docs/remote.md` and `CHANGELOG.md`):**
   - Update `docs/remote.md` (around line 81) to document that `ssh+docker://` uses `ControlPath=<dir>/sd<tag>-%C` namespaced by transport and canonical SSH authority so plain SSH and distinct SSH config aliases (such as different `SetEnv DOCKER_CONTEXT` stanzas) do not cross-share masters, while explicitly noting that editing `SetEnv` on the *same* alias without changing resolved `(host, port, user)` while a `ControlPersist=600` master is alive can still reuse that master until it exits.
   - Update `CHANGELOG.md` (`Unreleased`) to reflect authority-namespaced `ControlMaster` isolation for `ssh+docker://`.

## Risks / Trade-offs

- **[Residual 64-bit hash collision probability]** → Truncating SHA-256 to 64 bits yields ~2^-64 per-pair collision probability (birthday bound ~2^32 distinct aliases). Even if two distinct aliases ever collided on the 64-bit tag, `%C` still separates them whenever resolved `(local_host, remote_host, port, user)` differs; this residual limitation is explicitly stated in the spec and design rather than hidden behind an absolute claim.
- **[Same-authority `SetEnv` edits while `ControlPersist=600` is active]** → Because the tag hashes the canonical SSH authority string (not `~/.ssh/config` contents), changing `SetEnv DOCKER_CONTEXT` under the *same* alias name while a persisted master is alive reuses that master until it closes; documented in `docs/remote.md`.
- **[Tighter control directory budget (+16 bytes vs plain SSH)]** → Standard Linux (`/run/user/<uid>/hc-tui-ssh`) and macOS (`/tmp/hc-tui-ssh-<uid>`) directories retain 8–10 bytes of headroom even under a tightened `MAX_SOCKET_PATH - 17` bound; longer custom directories fall back cleanly to independent connections.
