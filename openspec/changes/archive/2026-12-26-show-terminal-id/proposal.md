# Proposal

## Why

Users running `hc` CLI commands (such as `hc send`, `hc read`, `hc wait`, or `hc kill`) alongside `hc-tui` need to identify the herdr-core terminal ID (`t1`, `t3p`, etc.) of the pane they are viewing without running `hc ls` or opening the jump navigator. Because `hc-tui` preserves herdr 0.9.5 cell-for-cell parity by default, surfacing terminal IDs in chrome must be an opt-in `[ui]` display setting.

## What Changes

- Add an opt-in `[ui] show_terminal_id` boolean configuration key (`hc-tui` only, default `false`), supported by startup config loading and live config reload.
  - **Config-key justification (per `CONTRIBUTING.md`)**: Showing `·(<id>)` is a persistent workflow trade-off (trading tab-bar and border horizontal density and default herdr 0.9.5 parity for `hc` CLI interoperability) that users want consistently across all local, remote, and scratch endpoints via `config.toml`, rather than toggling per-endpoint `ClientChromePreferences` JSON files. This follows the established precedent of `[ui] show_agent_labels_on_pane_borders`, `workspace_tab_rows`, and `compact_sidebar` without altering the herdr-parity `prefix+s` Settings overlay.
- Keep terminal ID display purely in the client rendering layer—never write `herdr.title` or issue extra RPCs—so existing, newly created, and externally created terminals display their IDs immediately on supported chrome surfaces without mutating core state or affecting other clients.
- Strip any remote machine prefix (`host-b/t3p` → `t3p`) to show the machine-local terminal ID (`$HC_TERMINAL_ID`). Document that commands issued from the local core against a remote terminal combine the workspace's machine name (shown by the sidebar machine section, or retrieved via `hc ls` / the `[keys] goto` navigator when viewport space permits) as `<machine>/<id>`.
- Classify each tab's pane membership using a single authoritative rule shared between the desktop tab bar and pane borders so both always agree, even under partially missing inventory.
- When `show_terminal_id = true` and a tab has a single pane, render the desktop tab bar label as `<tab_label>·(<id>)` (or `<tab_label>·(<id>) Z` if zoomed), while keeping `ClientShellTab.label` unmodified so `rename tab` edits the clean tab name and single-pane borders (`pane_borders = "always"`) do not duplicate the ID.
- When `show_terminal_id = true` and a tab has multiple panes (including when zoomed, in mobile layout, or when the tab bar is hidden), leave the desktop tab bar label clean and render the terminal ID in the top-left border title of every pane that draws a top border wider than 4 cells: `<id>` when no existing border label is present, or `<title>·(<id>)` (for example, `fix login·(t3p)`) when a manual `herdr.title`, OSC 7501 status title, or agent border label is present.
- Preserve the `·(<id>)` suffix (and `" Z"` on zoomed single-pane tabs) during narrow-width truncation on both pane borders and any clipped desktop tab, reserving cells that tab-bar overflow ellipses overwrite, using a single exact truncation threshold, and sharing the exact formatted border title width with pane mouse-tracking badges so they never overlap.
- Explicitly document unavailable chrome surfaces in `docs/layout.md`: single-pane tabs omit IDs whenever the desktop tab bar is not rendered (mobile layout `cols <= mobile_width_threshold`, `hide_tab_bar_when_single_tab = true` on a single-tab workspace, or `rows <= 1`), and multi-pane panes omit IDs only when they have no top border (`pane_borders = "off"`, or top-row panes with `pane_outer_borders = false`) or have `width <= 4`; note `hc ls` (and the configurable `[keys] goto` jump navigator when viewport size and label lengths permit) for full-address inspection.
- Document `[ui] show_terminal_id` in `docs/layout.md` and `CHANGELOG.md`.

## Capabilities

### New Capabilities
- `terminal-id-display`: Opt-in display of herdr-core terminal IDs in the desktop tab bar (for single-pane tabs) and pane top-left borders (for multi-pane tabs), with unified tab membership classification, suffix-preserving truncation, overflow-ellipsis reservation, and documented surface boundaries.

### Modified Capabilities
<!-- None; no existing OpenSpec capability specs exist in this repository. -->

## Impact

- **Configuration**: `crates/hc-tui/src/config/ui_options.rs` (`UiConfig`), `crates/hc-tui/src/chrome/mod.rs` (`ClientShellConfig`), live reload via `crates/hc-tui/src/app/reload.rs` (automatic via `from_config`).
- **Chrome & Rendering**: a new focused helper module `crates/hc-tui/src/chrome/terminal_id.rs`, `crates/hc-tui/src/chrome/render.rs`, `crates/hc-tui/src/chrome/tabs.rs`, `crates/hc-tui/src/chrome/panes_draw.rs`, `crates/hc-tui/src/app/pane_geometry.rs`, and `crates/hc-tui/src/app/draw.rs`.
- **Protocol / Core**: None. No new RPC calls, no `herdr.title` mutations, works identically on official `hc` and forks.
- **Docs & Tests**: `docs/layout.md`, `CHANGELOG.md`, and unit/render tests covering config parsing and live reload, single-pane and multi-pane tabs, partially missing inventory, duplicate short IDs across machines, clipped tabs with left/right overflow ellipses (mouse on/off, ASCII/CJK, zoomed `" Z"`), border width boundaries (`0..=4`, ASCII/CJK threshold, fallback), mouse badge clearance, single-pane vs. multi-pane rendering in mobile layout and with a hidden tab bar, and borderless panes.
