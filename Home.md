# Home Assistant Tweaks Wiki

Welcome to the Home Assistant Tweaks documentation. Here you will find detailed guides, options, and troubleshooting for every tweak included in the suite.

Open the in-app settings anytime with **`Cmd/Ctrl + Shift + M`** (or `HATweaks.openSettings()` in the browser console) to toggle any tweak or sub-feature. Changes apply immediately with zero reloads and sync per Home Assistant user account across desktop and the Companion App.

---

## All Tweaks Directory

### Context Menus

| Tweak | What it does | Details |
|---|---|:---:|
| **Automation + Script Context Menu** | Right-click (or long-press on touch) any automation or script row to Edit or Delete in place without full page reloads. | [Guide](Automation-script-context-menu) |
| **Editor Row Context Menu** | Right-click any trigger, condition, or action in the automation/script visual editor for Duplicate, Copy, Cut, YAML toggle, Disable/Enable, Run action, and Delete. | [Guide](Editor-row-context-menu) |
| **Dashboard Empty-Space Menu** | Right-click any blank area on your Lovelace dashboards to quickly create a New Automation or New Script. | [Guide](Dashboard-empty-space-menu) |

### Editor Enhancements

| Tweak | What it does | Details |
|---|---|:---:|
| **Auto-Collapse Editor** | Opens automation and script editors with blocks collapsed by default. Includes a convenient "Collapse All / Expand All" toolbar button. | [Guide](Auto-collapse-editor) |

### Lovelace & Dashboard Controls

| Tweak | What it does | Details |
|---|---|:---:|
| **Right-Click = Long Press** | Right-click any Lovelace card, tile, badge, or entity row to fire its `hold_action` (or more-info dialog) immediately without the default 500 ms delay. | [Guide](Right-click-long-press) |
| **Chips: Show After Active For** | Mushroom `chips-card` chips configured with `for:` / `active_for:` / `show_for:` / `duration:` stay hidden until their entity has remained in the target state for that duration. | [Guide](Chips-show-after-active-for) |

---

## Tweaks and Toggles Reference

| Toggle | Scope / Location | Default |
|---|---|:---:|
| **Automation + script context menu** | Dashboards, `/config` tables | `On` |
| ↳ `Edit` | Menu item → `/config/automation/edit/<id>` in place | `On` |
| ↳ `Delete` | Menu item → confirm, then delete via HA config API | `On` |
| ↳ `Run` *(in progress)* | Menu item → trigger now with confirmation toast | `Off` |
| ↳ `Turn on/off` *(in progress)* | Menu item → toggle automation state | `Off` |
| ↳ `View traces` *(in progress)* | Menu item → trace page in place | `Off` |
| ↳ `Copy entity ID` *(in progress)* | Menu item → copies e.g. `automation.morning_routine` | `Off` |
| **Editor row context menu** | `/config/automation/edit/*`, `/config/script/edit/*` | `On` |
| **Auto-collapse editor** | Same editor routes, plus toolbar button | `On` |
| **Dashboard empty-space menu** | Lovelace view backgrounds | `On` |
| ↳ `New Automation` | Empty-space item | `On` |
| ↳ `New Script` | Empty-space item | `On` |
| **Right-click = long press** | Lovelace cards, tiles, badges | `On` |
| **Chips: show after active for** | Mushroom `chips-card` chips (`for:`, etc.; state defaults to `on`) | `On` |

---

## Adding a New Tweak Page

To document a new tweak, create a markdown page named exactly matching the tweak title in Settings, follow the template below, and link it from `_Sidebar.md` and this page.

### Page Template

```md
One or two sentences on what it does.

## Use it

How to trigger it, and how to dismiss it.

## Turn it on

It's on by default. Press `Cmd/Ctrl + Shift + M` and switch on **Title, as in Settings**. Or run `HATweaks.openSettings()` in the browser console.

## Options

On the same page, under the tweak name:

Option | What it does | Default
--- | --- | ---
**Item** | What toggling it changes | On
```
