# Proposal

## Why

The current persistent drift notice (`CORE_DRIFT_BODY`, 104 characters, with `"Restart hc-tui"` starting at column 72) truncates its recovery instruction to `...different core. Rest` inside an 80-column desktop card (76 body columns) and drops the restart instruction completely on the 1-row mobile banner (`<= 64` columns). In addition, `notices::render` unconditionally preempts `app.notice` whenever `app.core_drift.is_some()`, permanently hiding transient input rejections and action errors behind the drift card, while `show_update_toast` can unconditionally overwrite an active transient notice in the single `app.notice` slot.

## What Changes

- Replace `CORE_DRIFT_TITLE` and `CORE_DRIFT_BODY` in `crates/hc-tui/src/app/notices.rs` with compact, action-first copy (`"Core changed — restart hc-tui"` [29 cols] and `"Restart hc-tui to connect to the new core."` [42 cols]), and omit the redundant body on the 1-row mobile banner (`<= mobile_width_threshold`, default 64 cols) so the restart guidance renders completely untruncated at 40, 64, and 80 columns (and every desktop width `> 64`).
- Scope the drift notice precedence strictly to drifted sessions (`app.core_drift.is_some()`), leaving non-drift notice precedence completely unchanged. In a drifted session, bounded 3-second transient error/action/input-rejection notices (`app.notice` where `!n.update`) render for their 3-second lifetime and return automatically to the persistent drift notice upon `expire_notice`, while the persistent drift notice supersedes all unbounded/persistent pane notices (including `Terminal size` / `take_control`, `Input drain failed`, `Terminal error`, and disconnect/unavailable states), `offline`, and passive update toasts—ensuring restart guidance is never permanently masked and no `take_control` action is offered against a drifted core.
- Guard `maybe_toast_update` / `show_update_toast` when `self.core_drift.is_some()` so a passive background update check never fires over a drifted session or overwrites a drifted session's active transient notice (leaving non-drift update toast behavior untouched and leaving `seen_toast_version` unset so the toast appears after restart).
- Add render, precedence, update-toast protection, and repeated-rejection tests in `crates/hc-tui/src/app/mod_tests/ssh_docker_endpoint.rs`, and update `docs/remote.md`, `docs/troubleshooting.md`, and `CHANGELOG.md` (`Unreleased`).

## Capabilities

### New Capabilities

<!-- None -->

### Modified Capabilities

- `ssh-docker-remote`: Update `User-visible UI drift state and restart guidance` to require compact action-first drift notice copy that displays restart guidance untruncated at 40, 64, and 80 columns and drifted-session precedence where bounded 3-second transient error/action/input-rejection notices remain visible (protected from passive update-toast overwrite) before returning to the persistent drift notice, while unbounded pane notices and passive update toasts never hide the restart instruction.

## Impact

- Affected source files:
  - `crates/hc-tui/src/app/notices.rs` (`CORE_DRIFT_TITLE`, `CORE_DRIFT_BODY`, `maybe_toast_update`, `show_update_toast`, `render`)
- Affected tests:
  - `crates/hc-tui/src/app/mod_tests/ssh_docker_endpoint.rs`
- Affected documentation:
  - `docs/remote.md`
  - `docs/troubleshooting.md`
  - `CHANGELOG.md` (`Unreleased`)
- No new dependencies; non-drift notice ordering and `notice_render.rs` widget geometry are unchanged.
