# Home Assistant Tweaks Wiki

> Small, native-feeling quality-of-life tweaks for the Home Assistant frontend. No YAML edits, no restarts after setup — just toggle and go.

`Docs for v1.21.0` · Settings: **`T`** · Console: `HATweaks.openSettings()`

---

## Quick start

1. Install via **Settings -> Marketplace -> Add from link** (on older versions: **Marketplace -> Custom repositories**), category **Plugin**, or copy `ha-tweaks.js` and `ha-tweaks-loader.js` to `<config>/www/`.
2. Add the `extra_module_url` loader line from the [main repo README](https://github.com/saihgupr/HomeAssistantTweaks#installation), then restart Home Assistant once.
3. Hard-refresh (`Cmd/Ctrl + Shift + R`), confirm `[HA Tweaks v1.21.0] Initialized` in the console.
4. Press **`T`** anywhere in HA to toggle tweaks. Changes apply instantly and sync per HA user across desktop and the Companion App.

> [!TIP]
> The settings-modal header (`Home Assistant Tweaks vX.Y`) is the source of truth for which version your browser is running — not the loader URL in your config.

---

## Browse by category

| Category | What you get | Start here |
|---|---|---|
| **Context menus** | Right-click automations, scripts, entity popups, editor rows, empty dashboard space, and quick search results | [Automation + script context menu](Automation-script-context-menu) |
| **Calmer editor** | Editors open collapsed with a Collapse All / Expand All button | [Auto-collapse editor](Auto-collapse-editor) |
| **Faster dashboards** | Instant hold actions, smarter Mushroom chips | [Right-click = long press](Right-click-long-press) |
| **Sidebar** | A native Marketplace entry in the sidebar and Edit sidebar | [Marketplace sidebar entry](Marketplace-sidebar-entry) |
| **Sidebar** | Drag sidebar items into any order you like | [Drag to reorder sidebar](Drag-to-reorder-sidebar) |

---

## All tweaks

| Tweak | What it does | Status | Guide |
|---|---|:---:|:---:|
| **Automation + script context menu** | Right-click any automation/script row for Edit / Delete in place on dashboards, in config tables, in quick search, and in the entity popup, or use left arrow to delete and right arrow to edit in search and the popup | Stable | [Guide](Automation-script-context-menu) |
| **Editor row context menu** | Right-click trigger / condition / action rows for Duplicate, Copy, Cut, YAML toggle, Disable, Run, Delete | Stable | [Guide](Editor-row-context-menu) |
| **Arrow keys in search and popup** | Left arrow deletes, right arrow edits an automation or script in quick search and in its entity popup | Stable | [Guide](Automation-script-context-menu) |
| **Auto-collapse editor** | Editors open collapsed + toolbar Collapse All / Expand All | Stable | [Guide](Auto-collapse-editor) |
| **Inline title rename** | Click the automation/script title in the editor header to rename it in place | Stable | [Guide](Inline-title-rename) |
| **Version history in editors** | Step through Version Control commits inside the editor and restore on save | Stable | [Guide](Version-history-in-editors) |
| **Dashboard empty-space menu** | Right-click blank dashboard canvas for New Automation / New Script | Stable | [Guide](Dashboard-empty-space-menu) |
| **Right-click = long press** | Right-click cards, tiles, badges, rows to fire `hold_action` instantly | Stable | [Guide](Right-click-long-press) |
| **Chips: show after active for** | Mushroom chips with `for:` stay hidden until the state holds that long | Stable | [Guide](Chips-show-after-active-for) |
| **Marketplace sidebar entry** | Adds the Marketplace to the main sidebar (toggle, no YAML, no restart, admin-only) | Stable | [Guide](Marketplace-sidebar-entry) |
| **Drag to reorder sidebar** | Hold and drag sidebar items; saves to HA's own sidebar order | Stable | [Guide](Drag-to-reorder-sidebar) |

Everything starts off on a fresh install, so you switch on only what you want. Your saved toggles carry over across updates.

---

## Suggested reading order

1. **[Automation + script context menu](Automation-script-context-menu)** — the most-used tweak; start here.
2. **[Editor row context menu](Editor-row-context-menu)** + **[Auto-collapse editor](Auto-collapse-editor)** — the editor combination.
3. **[FAQ](FAQ)** — answers to the most common questions.
4. **[Contributing](Contributing)** — how to add a tweak page in 5 steps.

---

## Community

To document a new tweak, see **[Contributing](Contributing)** for the page template, file naming, and linking checklist.

> [!NOTE]
> Upgrading from v1.8.2 or earlier (shipped as HA Mods)? The file was renamed to `ha-tweaks.js` — update your `extra_module_url` to the new path. Toggles migrate automatically; `HATweaks` replaces `HAMods` (`HAMods` still works as an alias).

---

*Suggestions and bug reports -> [open an issue](https://github.com/saihgupr/HomeAssistantTweaks/issues). Stability across monthly HA releases beats new bloat.*
