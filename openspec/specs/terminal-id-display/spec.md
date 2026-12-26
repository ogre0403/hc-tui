# terminal-id-display Specification

## Purpose

Lets users opt in to seeing each pane's herdr-core terminal ID directly in the desktop tab bar (for single-pane tabs) and pane top-left borders (for multi-pane tabs) without mutating stored labels or changing default herdr parity.

## Requirements

### Requirement: Opt-in `[ui] show_terminal_id` configuration
The client SHALL provide an opt-in boolean configuration option `show_terminal_id` under `[ui]` that defaults to `false` and applies both on startup and on live configuration reload.

#### Scenario: Default configuration preserves existing appearance
- **WHEN** `config.toml` omits `ui.show_terminal_id` or sets `ui.show_terminal_id = false`
- **THEN** neither desktop tab labels nor pane top-left borders include terminal IDs, matching baseline herdr 0.9.5 output

#### Scenario: Enabling and live-reloading `show_terminal_id`
- **WHEN** the user sets `show_terminal_id = true` under `[ui]` in `config.toml` and reloads configuration
- **THEN** the client parses the setting without diagnostics and immediately shows terminal IDs on applicable tabs and pane borders

### Requirement: Pure client-side display on supported chrome surfaces
When `show_terminal_id` is enabled, the client SHALL derive displayed terminal IDs strictly from terminal addresses in client rendering without writing `herdr.title` or issuing additional core RPC calls, applying only to supported chrome surfaces (visible desktop tab bar for single-pane tabs, and visible top pane borders wider than 4 cells for multi-pane tabs).

#### Scenario: Existing and externally created terminals display IDs on supported surfaces
- **WHEN** `show_terminal_id = true` and a workspace contains terminals created before enabling the setting or created outside `hc-tui`, rendered on a supported chrome surface
- **THEN** those terminals display their terminal IDs immediately and their `herdr.title` labels remain unchanged

#### Scenario: Single-pane tabs without a rendered desktop tab bar remain clean
- **WHEN** `show_terminal_id = true` and a single-pane tab is rendered in mobile layout (`cols <= mobile_width_threshold`), with a hidden tab bar (`hide_tab_bar_when_single_tab = true` on a single-tab workspace), or with `rows <= 1`
- **THEN** no terminal ID is drawn onto absent tab bars, mobile headers, single-pane borders, or terminal viewport cells

#### Scenario: Multi-pane panes without a qualifying top border do not overwrite viewport cells
- **WHEN** `show_terminal_id = true` and a pane in a multi-pane tab has no top border (`pane_borders = "off"` or `pane_outer_borders = false` on top-row panes) or has `width <= 4`
- **THEN** no terminal ID is drawn on its border or over its terminal viewport cells

### Requirement: Machine-local short ID formatting across endpoints
When `show_terminal_id` is enabled, the client SHALL strip any `<machine>/` prefix from remote terminal addresses so only the machine-local terminal ID is rendered, while keeping duplicate short IDs on different machines scoped to their own workspaces.

#### Scenario: Remote machine address renders local terminal ID segment
- **WHEN** `show_terminal_id = true` and a pane belongs to a remote machine with address `host-b/t3p`
- **THEN** the rendered terminal ID is `t3p` without the `host-b/` machine prefix

#### Scenario: Duplicate short IDs on different machines stay isolated
- **WHEN** `show_terminal_id = true` and both the local machine (`t3p`) and a remote machine (`host-b/t3p`) have active terminals
- **THEN** each machine's workspace renders `t3p` for its own pane without cross-machine leakage

### Requirement: Consistent single-pane vs. multi-pane tab classification
The desktop tab bar and pane border renderer SHALL classify each tab as single-pane or multi-pane using the same authoritative tab membership list so a tab never displays terminal IDs in both places or drops them due to disagreement.

#### Scenario: Partially missing inventory classifies consistently
- **WHEN** `show_terminal_id = true` and a tab's layout tree lists two terminals (`t1`, `t2`) while only `t1` is currently present in resolved inventory
- **THEN** both the desktop tab bar and the pane border renderer classify the tab identically as multi-pane, keeping the tab bar label clean and rendering each visible bordered pane's own terminal ID on its top-left border

### Requirement: Single-pane tabs append the terminal ID in the desktop tab bar
When `show_terminal_id` is enabled and a tab is classified as single-pane, the desktop tab bar SHALL render that tab's label as `<tab_label>·(<id>)` (or `<tab_label>·(<id>) Z` when zoomed), while leaving the stored tab label clean for editing and without duplicating the ID onto pane borders.

#### Scenario: Single-pane tab displays appended terminal ID
- **WHEN** `show_terminal_id = true` and a tab labeled `zsh` contains a single pane `t1`
- **THEN** the desktop tab bar renders `zsh·(t1)`

#### Scenario: Zoomed single-pane tab preserves the `Z` marker
- **WHEN** `show_terminal_id = true` and a single-pane tab labeled `zsh` with pane `t1` has its zoomed flag set
- **THEN** the desktop tab bar renders `zsh·(t1) Z`

#### Scenario: Renaming a single-pane tab edits the clean tab name
- **WHEN** `show_terminal_id = true` and the user opens the rename-tab dialog on a single-pane tab labeled `work` with pane `t3p`
- **THEN** the dialog input is pre-filled with `work` rather than `work·(t3p)`

#### Scenario: Single-pane tab with `pane_borders = "always"` does not duplicate the ID
- **WHEN** `show_terminal_id = true`, `pane_borders = "always"`, and a tab contains a single pane `t1`
- **THEN** the tab bar renders `<tab_label>·(t1)` and the pane's top border does not append `t1`

### Requirement: Multi-pane tabs show the terminal ID on each pane's top-left border
When `show_terminal_id` is enabled and a tab is classified as multi-pane, the desktop tab bar SHALL keep the tab label without any terminal ID, and every pane that renders a top border wider than 4 cells SHALL show its terminal ID at the top-left of its top border regardless of whether the desktop tab bar is visible.

#### Scenario: Multi-pane tab leaves the tab bar clean
- **WHEN** `show_terminal_id = true` and a tab labeled `work` contains panes `t2` and `t3p`
- **THEN** the desktop tab bar renders `work` without any terminal ID suffix

#### Scenario: Multi-pane pane without an existing title renders bare terminal ID
- **WHEN** `show_terminal_id = true`, a multi-pane tab has pane `t3p` with a visible top border wider than 4 cells and no reported title, manual label, or agent border label
- **THEN** the top-left of pane `t3p`'s top border renders `t3p`

#### Scenario: Multi-pane pane with an existing title appends the terminal ID
- **WHEN** `show_terminal_id = true`, a multi-pane tab has pane `t3p` with a visible top border wider than 4 cells and an existing border title `fix login` (from a manual label, OSC 7501 status title, or agent label)
- **THEN** the top-left of pane `t3p`'s top border renders `fix login·(t3p)`

#### Scenario: Zoomed multi-pane tab retains terminal ID on the zoomed pane border
- **WHEN** `show_terminal_id = true` and a multi-pane tab labeled `work` is zoomed on pane `t3p` with a visible top border
- **THEN** the desktop tab bar renders `work Z` without a terminal ID and the zoomed pane's top-left border includes `t3p`

#### Scenario: Multi-pane tab in mobile layout or with hidden tab bar still renders border IDs
- **WHEN** `show_terminal_id = true` and a multi-pane tab is rendered in mobile layout (`cols <= mobile_width_threshold`) or with a hidden tab bar (`hide_tab_bar_when_single_tab = true` on a single-tab workspace) and its panes have visible top borders wider than 4 cells
- **THEN** each pane's top-left border renders its terminal ID

### Requirement: Suffix-preserving narrow-width truncation
When a title with an appended `·(<id>)` suffix (or `·(<id>) Z` when zoomed) exceeds the available width, the client SHALL truncate the leading title with `…` whenever at least one fitting character of the title plus `…` plus the full suffix fits; otherwise it SHALL fall back to bare `<id>` (or `<id> Z`), truncating from the end only if the fallback itself exceeds the budget.

#### Scenario: Narrow pane border truncates ASCII or CJK title while preserving `·(<id>)`
- **WHEN** `show_terminal_id = true` and a pane of width 12 (content budget 8) has ASCII title `fix login` and terminal ID `t3p`, or width 13 (content budget 9) has CJK title `模块组织` and terminal ID `t3p`
- **THEN** the top border renders ` f…·(t3p) ` and ` 模…·(t3p) ` respectively, keeping `·(t3p)` intact

#### Scenario: Narrow pane border falls back to bare terminal ID when no title character fits before `…`
- **WHEN** `show_terminal_id = true` and a pane has width 11 (content budget 7) with ASCII title `fix login` and ID `t3p`, or width 12 (content budget 8) with CJK title `模块组织` and ID `t3p`
- **THEN** the top border falls back to ` t3p ` instead of rendering a contentless `…·(t3p)`

#### Scenario: Pane widths 0 through 4 omit border titles
- **WHEN** `show_terminal_id = true` and a multi-pane pane has `width` in `0..=4`
- **THEN** no border title is rendered on its top border

### Requirement: Overflow-ellipsis reservation and mouse badge clearance
Clipped desktop tabs SHALL reserve edge cells painted by tab-bar overflow ellipses before applying suffix-preserving truncation, and right-aligned pane mouse-tracking badges SHALL reserve space using the exact formatted border title width.

#### Scenario: Clipped desktop tabs preserve `·(<id>)` and avoid overflow ellipsis overwrite
- **WHEN** `show_terminal_id = true` and a desktop tab bar clips any visible single-pane tab (a single oversized tab, or the first/last visible tab among multiple tabs with left and/or right overflow ellipses, with `mouse_capture` either `true` or `false`, and with ASCII or CJK tab names)
- **THEN** the clipped tab reserves the edge cell(s) painted by overflow `…` markers before formatting so the `·(<id>)` suffix (and `" Z"` if zoomed) is preserved whenever it fits and is never overwritten by the overflow ellipsis

#### Scenario: Right-aligned pane mouse badge respects formatted border title width
- **WHEN** `show_terminal_id = true` and a pane displays both a top-left border title with `·(<id>)` and a right-aligned mouse-tracking badge
- **THEN** the mouse badge width calculation accounts for the full formatted border title so the badge never overwrites the terminal ID
