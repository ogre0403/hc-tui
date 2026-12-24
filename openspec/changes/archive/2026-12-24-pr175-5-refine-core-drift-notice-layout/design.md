# Design

## Context

See `proposal.md` for motivation and `specs/ssh-docker-remote/spec.md` for the behavioral contract.
In `crates/hc-tui/src/chrome/notice_render.rs`:
- **Mobile 1-row banner** (`area.width <= app.shell.mobile_width_threshold`, default `64` cols): renders `" ● " + title` (3-col prefix + title), followed by `" · " + body` only when `body` is `Some(non_empty)`.
- **Desktop card** (`area.width > 64`, e.g. `80` cols): allocates `content_width = max(width(title), width(body)) + 6` clamped to `area.width`, with `inner.width = width - 2`, rendering `● <title>` on row 0 and `body` indented by 2 cols (`inner.width - 2` cols available) on row 1.

In `crates/hc-tui/src/app/notices.rs`:
- `CORE_DRIFT_TITLE` (`"Remote core identity changed"`) and `CORE_DRIFT_BODY` (104 cols, `"Restart hc-tui"` at col 72) truncate `"Restart hc-tui"` at 80 columns and drop it at 40/64 columns.
- `notices::render` checks `if app.core_drift.is_some()` first, unconditionally swallowing `app.notice` (transient 3s input rejections and action errors).
- `app.notice` is a single `Option<Notice>` slot, and `show_update_toast` unconditionally overwrites `self.notice`, which can prematurely destroy an active 3-second transient notice when a background update check lands.

## Goals / Non-Goals

**Goals:**
- Ensure the persistent drift notice fits cleanly with zero truncation of `"restart hc-tui"` / `"Restart hc-tui"` at widths 40, 64, and 80 (and every desktop width `> 64`) without changing `notice_render.rs` layout rules.
- Preserve non-drift notice precedence (`app.notice` -> `pane.notice()` -> `offline`) 100% unchanged.
- In drifted sessions, allow bounded 3-second transient error/action/input-rejection notices (`app.notice` where `!n.update`) to render under the existing single-slot latest-notice-wins policy (uninterrupted by passive `show_update_toast` overwrite while drifted) and automatically return to the persistent drift notice upon `expire_notice`, while keeping the persistent drift notice strictly above all unbounded pane notices (`Terminal size` / `take_control`, `Input drain failed`, `Terminal error`, disconnect/unavailable states), `offline`, and passive update toasts.

**Non-Goals:**
- Changing non-drifted notice ordering or the shared `notice_render.rs` card/banner widget dimensions or mobile width threshold (`64` cols).
- Changing `CorePin` or post-drift reconnect/parking mechanics (handled in a separate change).

## Decisions

1. **Compact, action-first copy with mobile body suppression:**
   - Set:
     - `pub const CORE_DRIFT_TITLE: &str = "Core changed — restart hc-tui";` (29 display columns)
     - `pub const CORE_DRIFT_BODY: &str = "Restart hc-tui to connect to the new core.";` (42 display columns)
   - Exact column budget verification:
     - **Width 40 (mobile banner, `body: None`):** `" ● "` (3) + `CORE_DRIFT_TITLE` (29) = **32 cols <= 40** — completely untruncated, no awkward partial body word after `" · "`.
     - **Width 64 (mobile banner, `body: None`):** `" ● "` (3) + `CORE_DRIFT_TITLE` (29) = **32 cols <= 64** — completely untruncated, no duplicated `"restart hc-tui"` on one line.
     - **Width 80 (desktop card, `body: CORE_DRIFT_BODY`):** `content_width = max(29, 42) + 6 = 48 <= 80` (fits even at the narrowest desktop width `65`!). Row 0: `● Core changed — restart hc-tui` (31 cols <= 46 inner); Row 1: `Restart hc-tui to connect to the new core.` (42 cols <= 44 body cols) — completely untruncated!
   - Pass `None` as the mobile body when rendering the persistent drift notice (`!body.is_empty()` in `render_mobile_notice_banner` already suppresses `" · "` when body is empty/`None`).

2. **Strict drift-only precedence branch in `notices::render` (preserving non-drift order verbatim):**
   - **When `app.core_drift.is_some()` (drifted session):**
     1. If `let Some(notice) = app.notice.as_ref().filter(|n| !n.update)` → render that bounded 3-second transient error/action/input-rejection notice (`take_control = false`, `update = false`). Once `wake::wake_deadline` fires at `notice.deadline`, `expire_notice(now)` clears `self.notice` and the next draw automatically returns to the persistent drift notice.
     2. Otherwise → render `(CORE_DRIFT_TITLE, if mobile { "" } else { CORE_DRIFT_BODY }, false, false)`.
   - **When `app.core_drift.is_none()` (normal non-drifted session):**
     - Keep the EXACT existing precedence untouched:
       1. `app.notice` (both transient notices and update toasts)
       2. `pane.notice()`
       3. `offline`
   - *Why ALL unbounded `pane.notice()` variants (`Terminal size` / `take_control`, `Input drain failed`, `Terminal error`, `Terminal disconnected`, `Terminal unavailable`, `Reconnecting`, `Terminal loading`) rank below `core_drift`:*
     - None of those pane notices have a 3-second expiry deadline; letting any of them preempt `core_drift` would allow an unbounded notice to permanently hide `"Core changed — restart hc-tui"`.
     - Specifically for `Terminal size` (`take_control == true`): with Change 4, drift parks live panes in `State::Gone { permanent: true }` so `has_size_mismatch()` is false anyway, and even standalone, offering a clickable `take_control` action against a drifted core contradicts the restart-required policy and would arm `app.take_control_hit` against a drifted endpoint.
     - User-triggered input rejections (`pane.take_input_rejection()` → `app.reject_input(...)`) and action errors (`app.show_notice(...)`) flow through `app.notice` (`update: false`), so they DO render for their bounded 3-second lifetime and then return to `CORE_DRIFT`.

3. **Suppress passive `maybe_toast_update` / `show_update_toast` while drifted:**
   - Scope the guard strictly to `if self.core_drift.is_some()` in `App::maybe_toast_update` and `App::show_update_toast` (`crates/hc-tui/src/app/notices.rs`): return early *before* overwriting `self.notice` or persisting `seen_toast_version`.
   - *Rationale:* In a non-drifted session, `maybe_toast_update` runs only once when `update_check` resolves, so leaving non-drifted sessions completely untouched ensures update toasts are never silently dropped for the rest of a normal session. In a drifted session, the user must restart `hc-tui` anyway: skipping `maybe_toast_update` without persisting `seen_toast_version` prevents a passive update check from clobbering an active drifted-session transient notice or `CORE_DRIFT`, while allowing the update toast to appear normally on the restarted session.
   - *Single-slot latest-notice-wins policy:* `show_notice` retains its existing single-slot behavior—a newer distinct error/action notice replaces an older transient notice with a fresh 3-second deadline, while identical bodies deduplicate without extending the deadline—and `expire_notice` restores `CORE_DRIFT` once the active transient notice expires.

4. **Tests and documentation alignment:**
   - Update existing drift notice assertions in `crates/hc-tui/src/app/mod_tests/ssh_docker_endpoint.rs` to assert `"Core changed — restart hc-tui"`.
   - Add dedicated tests in `crates/hc-tui/src/app/mod_tests/ssh_docker_endpoint.rs` covering:
     1. Render assertions at widths **40**, **64**, and **80** (untruncated `"Core changed — restart hc-tui"` at 40 and 64 with no `" · "` tail; both `"Core changed — restart hc-tui"` and `"Restart hc-tui to connect to the new core."` untruncated at 80).
     2. Transient notice lifecycle while drifted: `reject_input` / `show_notice` displays immediately, repeated identical rejections within the 3s window do NOT extend the deadline, `expire_notice` past 3s restores `CORE_DRIFT`, and a subsequent rejection after `CORE_DRIFT` returns shows a fresh 3s notice before restoring `CORE_DRIFT` again.
     3. Passive update toast protection while drifted: triggering `show_update_toast` / `maybe_toast_update` while `core_drift.is_some()` (both with and without an active transient notice) does NOT overwrite the active transient notice or mask `CORE_DRIFT` and does NOT mark `seen_toast_version`; while non-drifted (`core_drift.is_none()`), `maybe_toast_update` still displays the update toast and marks `seen_toast_version` as before.
     4. Unbounded pane notices while drifted: `Terminal size` (`take_control = true`, also asserting `app.take_control_hit` stays empty), `Input drain failed`, `Terminal error`, `State::Gone`/`Down`, and `offline` do NOT mask `CORE_DRIFT`.
     5. Non-drift regression test: when `core_drift` is `None`, an update toast (`app.notice` with `update: true`) still takes precedence over a `Terminal size` pane notice (unchanged normal behavior).
   - Update `docs/remote.md` (line 85), `docs/troubleshooting.md` (line 43), and `CHANGELOG.md` (`Unreleased`) to reference `"Core changed — restart hc-tui"`.

## Risks / Trade-offs

- **[Continuous repeated input across 3-second expiry boundaries]** → While an identical transient notice is active (`< 3s`), `show_notice` deduplicates by body without extending its deadline, so `expire_notice` clears it at `t0 + 3s` and reveals `CORE_DRIFT`. However, once `self.notice` clears after 3 seconds, a *new* user keystroke or action attempt creates a fresh 3-second rejection notice (so continuous typing across 3-second intervals can repeatedly re-trigger 3-second rejection notices until the user stops typing for 3 seconds). This is an intentional UX trade-off so active user keystrokes always receive immediate rejection feedback while any 3-second pause returns to the persistent restart instruction.
- **[Unbounded `Input drain failed` / `Terminal error` pane notices suppressed while drifted]** → Because those pane fields have no expiry, prioritizing `CORE_DRIFT` prevents them from permanently hiding the restart instruction, while any new input rejection or action error still surfaces via the 3-second `app.notice` channel.
- **[Custom `mobile_width_threshold` below 32 columns]** → Extremely narrow terminals (< 32 cols) still clip safely in `put_segment` without panicking, while every width from 32 through 64 (mobile) and 65+ (desktop) renders `"Core changed — restart hc-tui"` untruncated.
