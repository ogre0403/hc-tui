# Spec Delta

## MODIFIED Requirements

### Requirement: User-visible UI drift state and restart guidance
The system SHALL latch and publish an event-driven core-identity drift notification whenever any `ssh+docker://` stream (subscription, RPC, or attach) fails with a `core.id` mismatch, waking an otherwise idle `hc-tui` UI once to surface a compact, action-first persistent restart notice (untruncated at narrow and standard widths) without swallowing bounded transient error/action notices, while degrading the primary endpoint status out of `Online`.

#### Scenario: Subscription, RPC-only, or attach-only core-ID mismatch wakes an idle UI and persists
- **WHEN** an otherwise idle, `Online` `hc-tui` session experiences a `core.id` mismatch on subscription, an independently opened RPC stream, or an independently opened attach stream (or if drift was latched before the UI subscribed) with no user input, watcher update, or manual redraw
- **THEN** the UI wakes via the event-driven drift notification without polling, displays a persistent notice identifying the remote core change and instructing the user to restart `hc-tui`, projects the primary endpoint status as `Attention` rather than `Online`, and preserves both across subsequent unrelated redraws without repeated spurious redraws

#### Scenario: Drift notice displays untruncated restart guidance at 40, 64, and 80 columns
- **WHEN** a drifted `hc-tui` session renders the persistent drift notice at terminal widths of 40 columns (narrow mobile banner), 64 columns (mobile banner threshold), and 80 columns (standard desktop card)
- **THEN** the rendered output contains the complete restart guidance untruncated at all three widths—showing the action-first title (`"Core changed — restart hc-tui"`) cleanly on the 1-row mobile banner at 40 and 64 columns without a truncated trailing body fragment, and showing both `"Core changed — restart hc-tui"` and `"Restart hc-tui to connect to the new core."` untruncated in the desktop card at 80 columns

#### Scenario: Drifted session shows bounded transient error/action notices without letting unbounded notices or passive update toasts mask restart guidance
- **WHEN** drift is latched and a transient error, action-refusal, or input-rejection notice is raised, a passive update check completes, or a pane carries an unbounded pane notice (`Terminal size` / `take_control`, `Input drain failed`, `Terminal error`, `Terminal disconnected`, `Terminal unavailable`, `Reconnecting`, or `Terminal loading`)
- **THEN** the transient error/action/input-rejection notice renders above the drift notice for its bounded 3-second lifetime (under the existing single-slot latest-notice-wins policy for newer errors, and uninterrupted by passive update toasts while drifted) and automatically returns to the persistent drift notice once its deadline expires, while unbounded pane notices (including `take_control`, so no take-control action is offered against a drifted core), offline banners, and passive update toasts never hide the persistent drift notice, and non-drifted sessions preserve their existing notice and update-toast behavior unchanged
