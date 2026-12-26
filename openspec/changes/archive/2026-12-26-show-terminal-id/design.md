# Design

## Context

See `proposal.md` for motivation, config-key justification, and scope, and `specs/terminal-id-display/spec.md` for normative behavior.

In `hc-tui`, desktop and pane chrome are split between projection and rendering:
- `crates/hc-tui/src/config/ui_options.rs` defines `UiConfig`, which `ClientShellConfig::from_config` (`crates/hc-tui/src/chrome/mod.rs`) projects into display settings. Live reload in `crates/hc-tui/src/app/reload.rs` rebuilds `ClientShellConfig::from_config` whenever `[ui]` is valid, so new `[ui]` booleans reload automatically.
- `crates/hc-tui/src/chrome/tabs.rs` renders the desktop tab bar from `ClientShellSnapshot` and `ClientShellConfig`. When multiple tabs overflow (`tabs.rs:111-150`), the last visible tab can be clipped (`width < desired`), and `tabs.rs:197-226` subsequently paints a 1-cell `"…"` overflow indicator onto the leftmost cell of the first visible tab (`first_visible > 0`) and/or the rightmost cell of the tab strip (`last_visible + 1 < tabs.len()`, overlapping the last cell of the last visible tab when flush right).
- `crates/hc-tui/src/project_snapshot.rs` builds `snapshot.tabs`, `snapshot.panes`, and `layouts: BTreeMap<String, TabLayout>`. `snapshot.panes` contains only inventory-resolved members (`term_by_id`), whereas `layouts[tab_id].root` holds the layout tree that `app/pane_geometry.rs::pane_infos` lays out into visible `PaneInfo` tiles and uses for its `multiple` zoomed-border check (`pane_geometry.rs:30-32`).
- `crates/hc-tui/src/app/draw.rs:160-183` resolves `pane_infos` and `border_label` and invokes `chrome::panes_draw::render_pane_borders_cached` and `chrome::panes_draw::render_pane_mouse_badges` unconditionally across desktop, mobile (`cols <= mobile_width_threshold`), and hidden-tab-bar layouts.
- `crates/hc-tui/src/chrome/tabs.rs` (426 lines) and `crates/hc-tui/src/chrome/panes_draw.rs` (312 lines) are near or above the ~400-line guideline (`AGENTS.md`), so formatting, membership classification, and truncation logic belong in a new focused helper module.

## Goals / Non-Goals

**Goals:**
- Introduce `[ui] show_terminal_id` (`default = false`) with byte-for-byte herdr 0.9.5 parity when disabled.
- Centralize terminal ID extraction, authoritative tab-pane membership classification, and suffix-preserving truncation in `crates/hc-tui/src/chrome/terminal_id.rs`.
- Keep `ClientShellTab.label`, `ClientShellPane.label`, and core `herdr.title` labels completely untouched.
- Ensure desktop tab clipping reserves cells painted by left/right overflow ellipses and preserves `" Z"` on zoomed single-pane tabs.
- Ensure `render_pane_borders_cached` and `render_pane_mouse_badges` consume the exact same formatted title width so mouse badges never collide with `·(<id>)`.
- Keep multi-pane border ID rendering consistent across desktop, mobile, and hidden-tab-bar layouts whenever a pane draws a top border wider than 4 cells.

**Non-Goals:**
- Adding a runtime toggle or a new tab in the `prefix+s` Settings overlay (config-key exception documented in `proposal.md`; a runtime toggle can be layered on later without breaking `[ui] show_terminal_id`).
- Writing `herdr.title` on pane creation or adding any new core RPC calls.
- Changing mobile header (`chrome/mobile.rs`), sidebar `workspace_tab_rows` (`chrome/sidebar_tab_rows.rs`), agent rows, outer window title (`app/window_title.rs`), or the jump navigator popup (`chrome/navigator.rs` / `chrome/navigator_render.rs`).
- Surfacing single-pane terminal IDs when the desktop tab bar is not rendered (mobile layout `cols <= mobile_width_threshold`, `hide_tab_bar_when_single_tab = true` on a single-tab workspace, or `rows <= 1`), or drawing multi-pane terminal IDs when a pane has no `Borders::TOP` (`pane_borders = "off"`, or top-row panes with `pane_outer_borders = false`) or has `width <= 4`.

## Decisions

### 1. Pure rendering-layer formatting vs. writing `herdr.title`
- **Decision**: Compute terminal ID decorations exclusively during rendering from `pane_id` (`Terminal.address`).
- **Rationale**: Works immediately for existing, newly created, and externally created (`hc run` / `herdr-app`) panes; requires zero extra RPC calls or `terminal.label` capability checks; avoids polluting `herdr.title` for other clients and avoids agent OSC 7501 `status.title` hiding the ID.
- **Alternative considered**: Calling `terminal.label` (`herdr.title = <id>`) in `operations/rpc.rs` after `terminal.run`. Rejected because existing/external panes would miss IDs, `reported_title` in `border_label` would hide `herdr.title`, and other clients would observe unexpected manual pane labels.

### 2. Config key `[ui] show_terminal_id` vs. per-endpoint runtime toggle
- **Decision**: Expose `show_terminal_id` under `[ui]` in `config.toml` (default `false`), supporting startup load and live reload.
- **Rationale**: Per `CONTRIBUTING.md`, new TOML keys require justification over persisted runtime toggles. `ClientChromePreferences` (`preferences.rs`) is stored per endpoint/socket hash, whereas displaying terminal IDs is a global workflow preference (opting to trade tab/border density and default herdr 0.9.5 parity for `hc` CLI address visibility across all local, remote, and scratch sessions). Placing it in `[ui]` matches `show_agent_labels_on_pane_borders`, `workspace_tab_rows`, and `compact_sidebar` and preserves the 5-tab herdr Settings overlay.
- **Alternative considered**: A keybind/menu toggle persisted in `ClientChromePreferences`. Deferred because users would have to re-enable it for every new remote or scratch endpoint, and no existing pane/tab chrome menu slot fits a global label toggle cleanly.

### 3. Surface boundaries for desktop, mobile, and hidden tab bars
- **Decision**: Treat the two display surfaces independently according to what chrome is actually rendered:
  - **Single-pane tabs** use the desktop tab bar only; when the desktop tab bar is not rendered (mobile layout `cols <= mobile_width_threshold`, `hide_tab_bar_when_single_tab = true` on a single-tab workspace, or `rows <= 1`), no single-pane terminal ID is shown and single-pane borders (`pane_borders = "always"`) remain undecorated.
  - **Multi-pane tabs** use pane top borders (`Borders::TOP` with `width > 4`) unconditionally—including in mobile layout and when the desktop tab bar is hidden—matching `app/draw.rs:160-183`, which already renders pane borders in all layouts.
- **Rationale**: Avoids inventing mobile-header or single-pane-border chrome while keeping multi-pane border rendering completely uniform and surprise-free whenever borders are visible.

### 4. Dedicated helper module `crates/hc-tui/src/chrome/terminal_id.rs`
- **Decision**: Implement shared helpers in `crates/hc-tui/src/chrome/terminal_id.rs`:
  - `short_terminal_id(address: &str) -> &str`: returns the substring after the first `/` if present, else `address` (`host-b/t3p` → `t3p`, `t1` → `t1`).
  - `format_with_terminal_id(label: Option<&str>, id: &str, trailing: &str, max_width: usize) -> String` (where `trailing` is `""` for normal borders/tabs and `" Z"` for zoomed single-pane tabs):
    - If `max_width == 0`, return `""`.
    - Let `fallback = if trailing.is_empty() { id.to_owned() } else { format!("{id}{trailing}") }`.
    - Trim `label`; treat empty/whitespace-only labels as `None`.
    - If `label` is `None`: return `truncate_end(&fallback, max_width)`.
    - If `label` is `Some(l)`:
      - Let `suffix = format!("·({id}){trailing}")` and `suffix_w = display_width(&suffix)`.
      - **Fits whole**: if `display_width(l) + suffix_w <= max_width`, return `format!("{l}{suffix}")`.
      - **Truncated title + intact suffix**: let `prefix_budget = max_width.saturating_sub(suffix_w)`. If `prefix_budget >= 2`, take the longest character prefix `prefix` of `l` with `display_width(&prefix) <= prefix_budget - 1`. If `!prefix.is_empty()`, return `format!("{prefix}…{suffix}")`.
      - **Fallback**: otherwise (not even one character of `l` + `…` fits before `suffix`), return `truncate_end(&fallback, max_width)`.
- **Rationale**: Provides one exact, mathematically unambiguous threshold shared by `specs/terminal-id-display/spec.md`, `tabs.rs`, and `panes_draw.rs`. Requiring `!prefix.is_empty()` guarantees neither narrow ASCII widths (`prefix_budget == 1`) nor leading 2-column CJK characters (`prefix_budget == 2` with a 2-col first char) ever emit a contentless `"…·(t3p)"`, falling back cleanly to `t3p` (or `t3p Z`).

### 5. One authoritative tab membership classification rule
- **Decision**: Add `tab_pane_membership` in `crates/hc-tui/src/chrome/terminal_id.rs` returning:
  ```rust
  pub(crate) enum TabPaneMembership {
      Empty,
      Single(String),
      Multi,
  }
  ```
  given `(snapshot: &ClientShellSnapshot, layouts: Option<&BTreeMap<String, crate::structure::TabLayout>>, workspace_id: &str, tab_id: &str)`:
  - When `layouts` contains `tab_id` with `Some(root)`: inspect `root.terminals()` (the exact membership `pane_geometry::pane_infos` lays out and uses for `multiple` borders): `0` → `Empty`, `1` → `Single(id)`, `>= 2` → `Multi`.
  - Otherwise (for example standalone `render_tab_bar` unit tests without a layout map, or a tab with no stored `root`): inspect `snapshot.panes` matching `(workspace_id, tab_id)` with the same `0 / 1 / >= 2` mapping.
- **Wiring**:
  - Pass `layouts: Option<&BTreeMap<String, crate::structure::TabLayout>>` through `ShellRenderState` (`chrome/render.rs`) into `render_tab_bar` (`chrome/tabs.rs`), populated from `Some(&app.projection.layouts)` in `app/draw.rs` (standalone callers pass `None`).
  - Use the exact same `tab_pane_membership` call in `app/draw.rs` / `app/pane_geometry.rs` to decide whether the focused tab is `Multi` for pane border IDs.
- **Rationale**: Guarantees tab bar and pane borders NEVER disagree—even when a layout tree contains a terminal ID missing from resolved inventory (`snapshot.panes` has 1 resolved member while `root` lays out 2 visible tiles). Also preserves `ClientShellTab`'s herdr-mirror struct layout without adding extra fields.

### 6. Tab bar clipping and overflow-ellipsis cell reservation (`chrome/tabs.rs`)
- **Decision**: When `config.show_terminal_id` is `true` and a tab has `TabPaneMembership::Single(pane_id)`:
  - Unclipped label is `<tab.label>·(<short_id>)` (plus `" Z"` when `tab.zoomed`), used to compute `desired_widths` as before (`display_width + 4`, min `MIN_TAB_WIDTH`).
  - During the visible-tab render loop (`tabs.rs:111-150`), compute whether this tab's `rect` will be overwritten on its left or right edge by the overflow ellipses painted at `tabs.rs:197-226`, using a shared coordinate helper for `left_ellipsis_x` and `right_ellipsis_x`:
    - `left_reserved`: `1` if `index == *tab_scroll && *tab_scroll > 0` (the left `"…"` paints at `rect.x`), else `0`.
    - `right_reserved`: `1` if `index + 1 < tabs.len()` and this tab is the last visible tab (`width < desired`, or the next tab cannot fit because `x + width + 1 >= tab_right`) and `rect.right() > right_ellipsis_x`, else `0`.
  - Compute `safe_width = width.saturating_sub(left_reserved + right_reserved)`.
  - If `display_width(&full_label) <= safe_width`, center `full_label` inside `[rect.x + left_reserved .. rect.right() - right_reserved]` (and fill reserved edge cells with tab background style before the ellipsis paints).
  - If `display_width(&full_label) > safe_width`, format with `format_with_terminal_id(Some(&tab.label), short_id, if tab.zoomed { " Z" } else { "" }, usize::from(safe_width))` and draw it into the safe sub-range so `·(<id>)` (and `" Z"`) is preserved whenever it fits and is never overwritten by left or right overflow `"…"`.
  - When `config.show_terminal_id` is `false`, keep the existing rendering path unchanged for exact herdr 0.9.5 parity.
- **Rationale**: Covers single oversized tabs, multi-tab strips clipping the last visible tab, left/right overflow ellipses, both `mouse_capture = true` and `false`, and zoomed single-pane tabs.

### 7. Structured `PaneBorderTitle` shared between borders and mouse badges (`chrome/panes_draw.rs`)
- **Decision**: Define `PaneBorderTitle { pub label: Option<String>, pub terminal_id: Option<String> }` with `format(&self, pane_width: u16) -> Option<String>`:
  - If `pane_width <= 4`, return `None`.
  - `budget = pane_width.saturating_sub(4) as usize`.
  - If `terminal_id` is `None`: call existing `pane_border_title(label, pane_width)` (unchanged baseline behavior).
  - If `terminal_id` is `Some(id)`: format via `format_with_terminal_id(label.as_deref(), id, "", budget)` and wrap in `" {} "` (returning `None` only if empty).
  - Both `render_pane_borders_cached` and `render_pane_mouse_badges` consume `&[PaneBorderTitle]`, guaranteeing identical width accounting.
  - No changes to `PaneBorderCache::key` are needed because `PaneBorderCache` caches only border line glyphs and always repaints titles per frame.

## Risks / Trade-offs

- **[Risk] Remote short IDs (`t3p` instead of `host-b/t3p`) cannot be pasted bare into a local-core `hc` command** → Mitigation: Document clearly in `docs/layout.md` that the displayed ID is the machine-local ID (`$HC_TERMINAL_ID`), and that local-core commands targeting a remote workspace use `<machine>/<id>` (with the machine name visible in the sidebar machine section, or full addresses available via `hc ls` and—when the popup fits and labels are not right-clipped—via the configurable `[keys] goto` jump navigator, default `prefix+g`).
- **[Risk] Single-pane tab widths grow by `3 + len(id)` cells (e.g., 6 cells for `·(t3p)`), causing horizontal tab overflow slightly earlier** → Mitigation: `tabs.rs` already computes `desired_widths` dynamically with `<` / `>` scroll buttons and `reveal_focused_tab`, overflow ellipsis cells are reserved before formatting, and `show_terminal_id` defaults to `false`.
- **[Risk] Changing `render_pane_borders_cached` / `render_pane_mouse_badges` signatures touches callers and tests** → Mitigation: Keep `PaneBorderTitle::from_label(Option<String>)` concise; audit all call sites (`app/draw.rs` and `panes_draw.rs` tests).
- **[Risk] Right-ellipsis prediction during the tab render loop could drift from the post-loop ellipsis painter at `tabs.rs:212-226`** → Mitigation: Factor the exact `left_ellipsis_x` and `right_ellipsis_x` coordinate computation into a small helper shared between the loop's reservation check and the post-loop ellipsis draw so they can never disagree.
