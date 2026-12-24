# Spec Delta

## MODIFIED Requirements

### Requirement: Multiplexed non-interactive SSH transport with fallback
The system SHALL open each `ssh+docker://` stream by spawning `ssh` with non-interactive hardening, disabled askpass prompts, optional `-p <port>`, opportunistic Unix `ControlMaster=auto` sharing using a transport- and 64-bit SHA-256 SSH-authority-namespaced `ControlPath` alongside `%C` when a usable control directory fits within the socket path bound (falling back cleanly to independent SSH connections otherwise), and bounded stderr diagnostic collection.

#### Scenario: SSH invocation uses non-interactive options and opportunistic ControlMaster when available
- **WHEN** opening a transport connection for `ssh+docker://alice@host-a/dev-box` on Unix with a usable control directory within the socket path bound
- **THEN** `ssh` is invoked with `-T`, `BatchMode=yes`, `ConnectTimeout=10`, `ServerAliveInterval=15`, `ServerAliveCountMax=4`, `ControlMaster=auto`, `ControlPath=<dir>/sd<tag>-%C` (where `<tag>` is the deterministic 13-character lowercase base32 encoding of the first 64 bits of SHA-256 over the transport domain and canonical SSH authority `[ssh_user@]<ssh_host>[:port]`), `ControlPersist=600`, `SSH_ASKPASS` removed, `SSH_ASKPASS_REQUIRE=never`, destination `alice@host-a`, and the remote `docker exec` command; concurrent initial opens succeed without error (allowing OpenSSH master-creation race fallback), subsequent streams to the same SSH authority (including different containers on the same host or equivalent IPv6 spellings) reuse an established master, and plain SSH (`Remote`) sockets (`<dir>/%C`) remain distinct from `ssh+docker://` sockets

#### Scenario: Distinct SSH config aliases with different SetEnv DOCKER_CONTEXT do not share a live ControlMaster
- **WHEN** two `~/.ssh/config` `Host` aliases with distinct 64-bit SHA-256 authority tags resolve to the same `(host, port, user)` with different `SetEnv DOCKER_CONTEXT` directives and the user connects via the second alias while the first alias's persistent `ControlMaster` is still active
- **THEN** each alias selects a distinct namespaced `ControlPath` socket, the second alias opens its own master and executes remote `docker exec` under its own `DOCKER_CONTEXT` rather than reusing the first alias's master, and subsequent streams to each alias still multiplex over that alias's own master (subject only to the negligible ~2^-64 per-pair residual collision probability of a 64-bit SHA-256 tag)

#### Scenario: SSH invocation falls back cleanly when ControlMaster directory is unavailable
- **WHEN** opening a transport connection off Unix, or when the control directory is absent, unsafe, or `<dir>/sd<tag>-%C` exceeds the `ControlPath` length bound
- **THEN** `ssh` omits `ControlMaster`, `ControlPath`, and `ControlPersist` options while retaining `-T`, non-interactive hardening, disabled askpass, destination, and remote `docker exec` command

#### Scenario: SSH port and IPv6 destination formatting
- **WHEN** opening a transport connection for `ssh+docker://alice@[::1]:2222/dev-box`
- **THEN** `ssh` receives `-p 2222` and destination `alice@::1` (without brackets) before the remote command

#### Scenario: Non-zero exit reports ssh+docker context and bounded stderr tail
- **WHEN** the `ssh` child process exits with a non-zero status and writes error output to stderr
- **THEN** the transport returns an exit error identifying the `ssh+docker` transport, the target host/container, the exit status, and the trimmed bounded stderr tail
