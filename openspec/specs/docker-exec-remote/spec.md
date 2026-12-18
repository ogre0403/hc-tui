# docker-exec-remote Specification

## Purpose

Lets users connect `hc-tui` directly to an `hc` session running inside a container using `--remote docker://[user@]<container>` over `docker exec`, without direct Docker Engine socket/TCP access from `hc-tui` or SSH inside the container.

## Requirements

### Requirement: Resolve docker remote target syntax
The client SHALL parse `--remote` values prefixed with `docker://` as a container target of the form `docker://[user@]<container>` and SHALL continue resolving all other `--remote` values as SSH targets.

#### Scenario: Container name without user
- **WHEN** user runs `hc-tui --remote docker://dev-box`
- **THEN** client resolves a Docker exec endpoint with container `dev-box`, no user override, and the normalized session name

#### Scenario: Container name with optional user
- **WHEN** user runs `hc-tui --remote docker://alice@dev-box --session work`
- **THEN** client resolves a Docker exec endpoint with user `alice`, container `dev-box`, and session `work`

#### Scenario: Local socket rules are ignored
- **WHEN** `HC_SOCKET` or `XDG_RUNTIME_DIR` is set alongside `--remote docker://dev-box`
- **THEN** client ignores local socket resolution rules while still honoring `--session` and `HC_SESSION`

### Requirement: Reject unsafe or malformed docker targets
The client SHALL accept only `docker://` container identifiers matching `[a-zA-Z0-9][a-zA-Z0-9_.-]*` and optional `user` specs matching `<name-or-uid>[:<group-or-gid>]` where each segment matches `[a-zA-Z0-9_][a-zA-Z0-9_.-]*`, rejecting all other values (including empty names, leading `-`, `@`, `/`, invalid `:`, whitespace, and control characters) with a usage error before spawning any process.

#### Scenario: Empty container name
- **WHEN** user supplies `--remote docker://` or `--remote docker://alice@`
- **THEN** endpoint resolution fails with a usage error

#### Scenario: Leading hyphen option injection
- **WHEN** user supplies `--remote docker://--privileged` or `--remote docker://-u@dev-box`
- **THEN** endpoint resolution fails with a usage error and does not invoke `docker`

#### Scenario: Valid numeric uid and gid user spec
- **WHEN** user supplies `--remote docker://1000:1000@dev-box`
- **THEN** client resolves user `1000:1000` and container `dev-box`

#### Scenario: Invalid container or user syntax
- **WHEN** user supplies `--remote docker://dev:box`, `--remote docker://alice@bob@dev-box`, `--remote docker://my/dev-box`, `--remote "docker://dev box"`, or `--remote "docker://alice @dev-box"`
- **THEN** endpoint resolution fails with a usage error

### Requirement: Connect via non-PTY direct docker exec pipe
The transport SHALL establish each stream by spawning `docker exec -i [-u <user>] <container> hc connect --session <session>` directly without a TTY (`-t`) and without a shell wrapper, passing the normalized session name directly as an argument.

#### Scenario: Default user argument vector
- **WHEN** transport connects to Docker target `docker://dev-box` for session `default`
- **THEN** it executes `docker` with arguments `exec`, `-i`, `dev-box`, `hc`, `connect`, `--session`, `default`

#### Scenario: Explicit user argument vector
- **WHEN** transport connects to Docker target `docker://alice@dev-box` for session `my work`
- **THEN** it executes `docker` with arguments `exec`, `-i`, `-u`, `alice`, `dev-box`, `hc`, `connect`, `--session`, `my work` with no shell quoting added

#### Scenario: Missing docker binary
- **WHEN** `docker` cannot be spawned on `PATH`
- **THEN** transport returns a spawn error naming `docker`

### Requirement: Bounded stderr diagnostics and child lifecycle cleanup
The transport SHALL drain `docker exec` stderr into a bounded tail, report nonzero exit status with the container context and stderr tail, close gracefully when closed after stdin EOF, and terminate and reap the child process on drop or timeout.

#### Scenario: Nonzero container exit reports stderr tail
- **WHEN** `docker exec` exits nonzero after writing an error such as container not running or `hc` not found
- **THEN** transport reports an exit failure including the container target, exit status, and bounded stderr tail

#### Scenario: Orderly close and drop reaping
- **WHEN** caller closes the connection (or drops the write half of a split connection and invokes guard close)
- **THEN** child stdin closes cleanly and transport waits up to the close timeout before killing and reaping the process

#### Scenario: Unclosed guard drop kills child
- **WHEN** caller drops an unclosed connection or guard without calling close
- **THEN** transport terminates and reaps the `docker exec` child process without waiting for the close timeout

### Requirement: Treat docker endpoint as a remote core in client behavior
The client SHALL treat a `docker://` endpoint as a remote core: it SHALL NOT auto-start a core, SHALL NOT treat host `HC_TERMINAL_SOCKET` as nested self-attachment, SHALL NOT probe branch paths relative to host `$HOME`, and SHALL upload clipboard images via `terminal.put` or `put_chunks`.

#### Scenario: No local or container core auto-start
- **WHEN** `hc-tui --remote docker://dev-box` connects before a core is listening
- **THEN** client does not invoke local `hc server start` or `docker exec ... hc server start`

#### Scenario: Host terminal nesting guard does not block docker endpoint
- **WHEN** `hc-tui --remote docker://dev-box` is launched inside a host `hc` terminal with `HC_TERMINAL_ID` and `HC_TERMINAL_SOCKET` set
- **THEN** client permits startup and does not pass the host terminal ID as the remote caller

#### Scenario: Clipboard image paste uses remote upload
- **WHEN** user pastes an image in a pane on a `docker://dev-box` endpoint
- **THEN** client uploads the image to the containerized core via `terminal.put` or `put_chunks`

### Requirement: Isolate client preferences and redact diagnostic snapshots
The client SHALL key saved chrome preferences by the full `docker://[user@]<container>` target and session name, supply that full target as `{machine}` to external file openers for primary-core panes (while preserving the linked machine identifier for secondary `machine/tN` panes), and omit the container and user names from diagnostic snapshots.

#### Scenario: Preferences do not collide with SSH host of same name
- **WHEN** user connects to `--remote dev-box` over SSH and `--remote docker://dev-box` over Docker
- **THEN** each endpoint resolves a distinct preferences file path

#### Scenario: External opener machine substitution precedence
- **WHEN** external opener expands `{machine}` on a primary `docker://dev-box` pane versus a secondary `host-b/t1` pane
- **THEN** the primary pane receives `docker://dev-box` and the secondary pane receives `host-b`

#### Scenario: Diagnostic snapshot redacts container target
- **WHEN** a diagnostic snapshot is generated for `--remote docker://alice@dev-box`
- **THEN** the snapshot records endpoint transport `"docker"` and contains neither `dev-box` nor `alice`
