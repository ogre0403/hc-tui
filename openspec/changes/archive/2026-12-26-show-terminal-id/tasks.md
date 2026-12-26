# Tasks

## 1. Configuration, Live Reload, and Documentation

- [x] 1.1 Add `pub show_terminal_id: bool` (default `false`) to `UiConfig` in `crates/hc-tui/src/config/ui_options.rs` and wire it into `ClientShellConfig` (`crates/hc-tui/src/chrome/mod.rs`); verify with unit tests that it defaults to `false`, parses `show_terminal_id = true` without diagnostics, projects onto `ClientShellConfig`, and updates on `reload_config`.
- [x] 1.2 Document `[ui] show_terminal_id` (marked `hc-tui` only, default `false`) in `docs/layout.md`—including machine-local short IDs and `<machine>/<id>` targeting for remote machines (via the sidebar machine section, `hc ls`, or the configurable `[keys] goto` jump navigator—default `prefix+g`—when viewport size and label lengths permit), single-pane unavailable surfaces (mobile layout, `hide_tab_bar_when_single_tab = true` on a single-tab workspace, `rows <= 1`), multi-pane border display across desktop/mobile/hidden-tab-bar layouts, and borderless/`width <= 4` omissions—and add an entry under `## Unreleased` in `CHANGELOG.md`; verify the documented rules match `specs/terminal-id-display/spec.md`.

## 2. Shared Terminal ID Formatting and Membership Helper

- [x] 2.1 Create `crates/hc-tui/src/chrome/terminal_id.rs` (wired in `crates/hc-tui/src/chrome/mod.rs`) implementing `short_terminal_id`, `tab_pane_membership`, `format_with_terminal_id`, and `PaneBorderTitle::format`; verify with unit tests covering local (`t1`) and remote (`host-b/t3p`) addresses, empty/whitespace titles, `title·(id)` and zoomed `title·(id) Z` formatting, exact ASCII and CJK truncation thresholds (including `width` `0..=4`, `prefix_budget == 1`, leading 2-col CJK at `prefix_budget == 2` vs `3`, and fallback to bare `<id>` / `<id> Z`), and `tab_pane_membership` with both complete and partially missing inventory.

## 3. Single-Pane Desktop Tab Bar Rendering

- [x] 3.1 Pass `layouts: Option<&BTreeMap<String, crate::structure::TabLayout>>` through `ShellRenderState` (`crates/hc-tui/src/chrome/render.rs`) from `crates/hc-tui/src/app/draw.rs` into `render_tab_bar` (`crates/hc-tui/src/chrome/tabs.rs`), using `tab_pane_membership` so single-pane tabs render `<tab_label>·(<short_id>)` (preserving `" Z"` when zoomed) with a shared overflow-ellipsis coordinate helper that reserves left/right ellipsis cells before suffix-preserving truncation, while leaving `ClientShellTab.label` untouched, multi-pane tabs clean, and `show_terminal_id = false` byte-for-byte unchanged.
- [x] 3.2 Add rendering and dialog tests covering: single-pane local (`t1`) and remote (`host-b/t3p`) tabs, duplicate short IDs across two endpoints (`t3p` and `host-b/t3p`), multi-pane tabs, partially missing inventory (layout root with 2 panes, 1 resolved in `snapshot.panes`), `show_terminal_id = false` parity, zoomed single-pane `" Z"` preservation under clipping, single oversized clipped tab, multi-tab strips with left overflow, right overflow, and both-edge overflow ellipses (`mouse_capture` both `true` and `false`, ASCII and CJK labels), single-pane tabs under `hide_tab_bar_when_single_tab = true` and mobile layout (`cols <= mobile_width_threshold`), and `rename_tab` pre-filling the clean tab label.

## 4. Multi-Pane Top-Left Border Rendering and Mouse Badge Alignment

- [x] 4.1 Update `crates/hc-tui/src/chrome/panes_draw.rs`, `crates/hc-tui/src/app/pane_geometry.rs`, and `crates/hc-tui/src/app/draw.rs` to use `tab_pane_membership` and pass `PaneBorderTitle` to both `render_pane_borders_cached` and `render_pane_mouse_badges`, showing `<id>` or `<title>·(<id>)` on multi-pane tabs across desktop, mobile, and hidden-tab-bar layouts (including zoomed multi-pane tabs and partially missing inventory) while passing `terminal_id: None` on single-pane tabs (even with `pane_borders = "always"`) and leaving borderless or `width <= 4` panes untouched.
- [x] 4.2 Add unit and render tests covering: bare `<id>`, `<title>·(<id>)` with manual `herdr.title`, OSC 7501 `status.title`, and `show_agent_labels_on_pane_borders`, exact narrow ASCII/CJK threshold and fallback, widths `0..=4`, right-aligned mouse badge width clearance without overlap, zoomed multi-pane tabs, multi-pane tabs rendered in mobile layout (`cols <= mobile_width_threshold`) and with `hide_tab_bar_when_single_tab = true`, partially missing inventory consistency between tab bar and borders, duplicate short IDs on local vs. remote workspaces, `pane_borders = "always"` on single-pane tabs, and `pane_borders = "off"` / `pane_outer_borders = false` non-destructive behavior.

## 5. Full Verification

- [x] 5.1 Run `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, and `cargo test`, verifying all checks pass with zero warnings and modified source files stay within the ~400-line guideline.
