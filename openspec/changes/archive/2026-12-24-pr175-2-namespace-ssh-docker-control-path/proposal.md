# Proposal

## Why

`ssh+docker://` currently shares `ControlPath=<dir>/%C` with plain SSH (`Remote`) and across all SSH aliases. Because OpenSSH computes `%C` solely from the resolved `(local_host, remote_host, port, user)` tuple—ignoring the `~/.ssh/config` `Host` alias name and `SetEnv` directives—two aliases pointing at the same `(host, port, user)` with different `SetEnv DOCKER_CONTEXT=...` settings can reuse the first alias's live `ControlMaster`, executing `docker exec` in the wrong Docker context and causing `CorePin` to pin the wrong core on the first handshake.

## What Changes

- Namespace `ssh+docker://` `ControlPath` sockets by transport kind and canonical SSH authority (`ControlPath=<dir>/sd<tag>-%C`, where `<tag>` is a 13-character lowercase RFC 4648 base32 encoding of the first 64 bits of SHA-256 over `"ssh+docker\0" + canonical_ssh_authority`), keeping plain SSH (`Remote`) on `ControlPath=<dir>/%C`.
- Account for the namespace prefix length (`16` bytes for `sd<13-base32>-`) in `control_options`'s `ControlPath` length bound check so fallback triggers accurately whenever `<dir>/sd<tag>-%C` would exceed the socket path limit.
- Update `endpoint_ssh_docker` and `transport_ssh_docker` tests for the namespaced `ControlPath` and add deterministic SHA-256/tag test vectors, and add an isolated `sshd_ssh_docker` regression test exercising two `~/.ssh/config` aliases targeting the same `(127.0.0.1, port, user)` with different `SetEnv DOCKER_CONTEXT` values while the first alias's `ControlMaster` remains active.
- Update `docs/remote.md` and the `Unreleased` section of `CHANGELOG.md` to document `ssh+docker://` authority-namespaced `ControlPath` isolation and same-authority `ControlPersist` reuse behavior.

## Capabilities

### New Capabilities

<!-- None -->

### Modified Capabilities

- `ssh-docker-remote`: Update `Multiplexed non-interactive SSH transport with fallback` so `ssh+docker://` namespaces its `ControlPath` by transport and a 64-bit SHA-256 tag of the canonical SSH authority alongside `%C`, isolating plain SSH and distinct SSH aliases (such as different `SetEnv DOCKER_CONTEXT` stanzas) while preserving multiplexing within the same authority.

## Impact

- Affected source files:
  - `crates/hc-proto/Cargo.toml` (add `sha2` dependency with `default-features = false`)
  - `crates/hc-proto/src/endpoint/mod.rs` (`control_options`, `ssh_base_argv`)
  - `crates/hc-proto/src/endpoint/control_tag.rs` (new focused module for SHA-256 + RFC 4648 base32 authority-tag derivation, keeping `ssh_docker.rs` under the ~400-line file-size guideline)
  - `crates/hc-proto/src/endpoint/ssh_docker.rs` (`SshDocker::argv`)
- Affected tests:
  - `crates/hc-proto/tests/endpoint_ssh_docker.rs`
  - `crates/hc-proto/tests/transport_ssh_docker.rs`
  - `crates/hc-proto/tests/sshd_ssh_docker.rs`
- Affected documentation:
  - `docs/remote.md`
  - `CHANGELOG.md` (`Unreleased`)
- Adds one maintained pure-Rust build-time dependency (`sha2`); plain `Remote` `ControlPath` format is unchanged.
