# Automation + script context menu

> Right-click (or long-press on touch) an automation or script row to jump straight to Edit or Delete, in place, without a page reload. Works on dashboards, in configuration tables, in quick search, and inside the entity's own popup. In search and in the popup, the arrow keys do the same two actions.

`Status: Stable` · `Default: Off` · Settings: `T`

## Use it

Right-click an automation or script entity row in a dashboard, a Lovelace card, a `/config` table, or a quick search result (`E` / `Ctrl+K`). On touch, press and hold about 550 ms without moving your finger.

The same menu works inside the entity popup. Open an automation or script (click its card, row, or name), then right-click or long-press anywhere in the popup. It is part of the same settings toggle and the same Edit / Delete switches, so switching the tweak off, or either item off, removes it from the popup too. Popups for other entity types (lights, sensors, and so on) keep the browser's own right-click menu.

In quick search, the menu opens above the results. Dismissing it keeps the search open; picking Edit or Delete closes the search first, then performs the action.

### Arrow keys

There is a faster path on both surfaces. **Left arrow deletes, right arrow edits** the automation or script you are looking at:

- In quick search, the keys act on the highlighted result, and a small strip under the results shows `← Delete` and `→ Edit` while an automation or script row is selected.
- In the entity popup, the keys act on the entity it shows. Deleting keeps the popup open and asks for confirmation in front of it.

Both keys follow the options below, so turning Edit or Delete off removes that half. When the highlighted row or the open popup is another entity type (a light, a sensor, and so on) the arrows behave normally again.

- **Edit:** opens `/config/automation/edit/<id>` or `/config/script/edit/<id>` in place (no full page reload).
- **Delete:** asks for confirmation, then deletes through HA's native config API.
- **Close it:** click outside the menu, right-click the backdrop, or press **Escape**.

The menu stays out of your way: right-clicks inside text fields, dropdowns, dialogs that are not the entity popup, and the tweak's own UI pass through to the browser. Two exceptions get the menu: automation and script results in the quick search dialog, and the popup of an automation or script entity. Inside `/config/automation/edit/*` and `/config/script/edit/*` this menu yields to the [Editor row context menu](Editor-row-context-menu), so a right-click on a trigger/condition/action row never shows Edit/Delete here.

## Turn it on

It's off by default — fresh installs start clean and you switch on what you want. Updates never change your saved toggles. Press `T` (or run `HATweaks.openSettings()` in the browser console) and switch on **Automation + script context menu**. The entity popup is part of that same switch, so there is nothing extra to enable. Turning individual items off under **Options** removes them from the popup too.

Rows with children stay folded until you need them: the panel opens with every group collapsed, switching a tweak on opens its group, and a chevron on the right opens or closes it by hand. Searching always shows the rows that match.

## Options

On the same page, under **Automation + script context menu**:

Option | What it does | To begin with
--- | --- | ---
**Edit** | Navigates directly to the automation/script editor in place | On
**Delete** | Confirms, then deletes the automation/script | On

The arrow keys have their own **Arrow keys in search and popup** row further down the panel, outside this group. It turns the shortcuts off without touching the menu.

Run, Turn on/off, View traces, and Copy entity ID are planned but not exposed in settings yet.

## FAQ

**Why does Edit or Delete say "No UI ID"?**

That entry has neither an `id` attribute nor a registry `unique_id` (typically YAML without a UI id). HA itself can't edit or delete it from the UI either.

**Why doesn't anything happen on long-press while I'm scrolling?**

That's intentional. Moving your finger more than ~10 px, or scrolling at all, cancels the 550 ms timer so normal dashboard scrolling never opens a menu.

**I turned every item off and now I get a toast.**

That's the tweak telling you the menu would be empty. Press `T` and switch at least one item back on.

---

## Related

- [Editor row context menu](Editor-row-context-menu) — right-click inside the editor itself
- [Dashboard empty-space menu](Dashboard-empty-space-menu) — right-click blank dashboard space

**Next:** [Editor row context menu](Editor-row-context-menu) · [Back to Home](Home)
