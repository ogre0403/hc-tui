# ssh-control-path Specification

## Purpose

Defines the shared Unix `ControlPath` socket-length ceiling and control-directory character/path sanitization rules applied across all SSH-based remote transports (`Remote` and `SshDocker`) so opportunistic `ControlMaster` falls back cleanly rather than failing OpenSSH option parsing or `bind(2)`.

## Requirements

### Requirement: Platform-derived ControlPath bound reserves OpenSSH temporary bind suffix
The system SHALL compute the maximum permitted expanded Unix `ControlPath` length as `MAX_SOCKET_PATH.saturating_sub(17)` (90 bytes on Linux, 86 bytes on macOS) and SHALL omit `hc-tui`'s `ControlMaster`, `ControlPath`, and `ControlPersist` options whenever `<dir>/<prefix>%C` (with `%C` counted as 40 bytes and `<prefix>` counted at its exact byte length) exceeds that bound.

#### Scenario: Expanded ControlPath at the exact platform bound includes ControlMaster options and creates a reusable master
- **WHEN** generating SSH arguments and connecting on Unix with an absolute safe control directory whose expanded `<dir>/<prefix>%C` byte length equals `MAX_SOCKET_PATH.saturating_sub(17)` (for either plain SSH with empty prefix or `ssh+docker://` with its namespace prefix)
- **THEN** the generated SSH arguments include `ControlMaster=auto`, `ControlPath=<dir>/<prefix>%C`, and `ControlPersist=600`, and OpenSSH can bind the temporary socket, create the control socket, and reuse the master across subsequent streams

#### Scenario: Expanded ControlPath one byte over the platform bound omits hc-tui control options
- **WHEN** generating SSH arguments on Unix with a control directory whose expanded `<dir>/<prefix>%C` byte length equals `MAX_SOCKET_PATH.saturating_sub(17) + 1` (paths that fit `sun_path` directly but overflow when OpenSSH appends `.` plus 16 random characters)
- **THEN** the generated SSH arguments omit `ControlMaster`, `ControlPath`, and `ControlPersist` (leaving any connection sharing up to the user's own SSH configuration) while retaining all other non-interactive SSH options and the remote command

### Requirement: Control directory option-safety sanitization with clean fallback
The system SHALL emit Unix `ControlMaster`, `ControlPath`, and `ControlPersist` options only for absolute, valid UTF-8 control directory paths free of whitespace, single quotes, double quotes, `%` tokens, and control characters, and SHALL omit those options without creating the directory when a configured directory violates these rules.

#### Scenario: Control directory with whitespace, quotes, percent tokens, control characters, or non-UTF-8 bytes omits control options
- **WHEN** the resolved control directory is non-UTF-8 or contains ASCII/Unicode whitespace (such as space, tab, newline, or `\u{00A0}`), `'`, `"`, `%`, or ASCII/Unicode control characters (for example via an `XDG_RUNTIME_DIR` containing spaces or `%C`)
- **THEN** `ControlMaster`, `ControlPath`, and `ControlPersist` are omitted from the SSH arguments (leaving any connection sharing up to the user's own SSH configuration), transport connection proceeds without OpenSSH option-parsing errors, and `control_dir` resolution does not create an unusable `hc-tui-ssh` directory inside that path

#### Scenario: Non-absolute or directly empty control directory omits control options while empty XDG_RUNTIME_DIR keeps default parent fallback
- **WHEN** a control directory passed directly to argument construction is empty or relative (including a `~`-prefixed path that OpenSSH would tilde-expand), or `XDG_RUNTIME_DIR` is set to a non-empty relative or `~`-prefixed path
- **THEN** `ControlMaster`, `ControlPath`, and `ControlPersist` are omitted and `control_dir` resolution returns `None` without creating a relative directory, whereas an unset or empty `XDG_RUNTIME_DIR=""` continues to select the default fallback parent directory (`$TMPDIR` on Linux, `/tmp` on macOS)
