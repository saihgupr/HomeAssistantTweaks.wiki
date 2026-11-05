# Automation + script context menu

> Right-click (or long-press on touch) an automation or script row to jump straight to Edit or Delete, in place, without a page reload.

`Status: Stable` · `Default: Off` · Settings: `Cmd/Ctrl + Shift + M`

## Use it

Right-click an automation or script entity row in a dashboard, a Lovelace card, or a `/config` table. On touch, press and hold about 550 ms without moving your finger.

- **Edit:** opens `/config/automation/edit/<id>` or `/config/script/edit/<id>` in place (no full page reload).
- **Delete:** asks for confirmation, then deletes through HA's native config API.
- **Close it:** click outside the menu, right-click the backdrop, or press **Escape**.

The menu stays out of your way: right-clicks inside text fields, dialogs, dropdowns, more-info popups, and the tweak's own UI pass through to the browser. Inside `/config/automation/edit/*` and `/config/script/edit/*` this menu yields to the [Editor row context menu](Editor-row-context-menu), so a right-click on a trigger/condition/action row never shows Edit/Delete here.

## Turn it on

It's off by default — fresh installs start clean and you switch on what you want. Updates never change your saved toggles. Press `Cmd/Ctrl + Shift + M` (or run `HATweaks.openSettings()` in the browser console) and switch on **Automation + script context menu**.

## Options

On the same page, under **Automation + script context menu**:

Option | What it does | To begin with
--- | --- | ---
**Edit** | Navigates directly to the automation/script editor in place | On
**Delete** | Confirms, then deletes the automation/script | On
**Run** *(in progress)* | Triggers the automation or runs the script immediately | Off
**Turn on/off** *(in progress)* | Toggles an automation's enabled state (scripts stay on) | Off
**View traces** *(in progress)* | Opens the execution trace page in place | Off
**Copy entity ID** *(in progress)* | Copies e.g. `automation.morning_routine` to the clipboard | Off

## FAQ

**Why does Edit or Delete say "No UI ID"?**

That entry has neither an `id` attribute nor a registry `unique_id` (typically YAML without a UI id). HA itself can't edit or delete it from the UI either.

**Why doesn't anything happen on long-press while I'm scrolling?**

That's intentional. Moving your finger more than ~10 px, or scrolling at all, cancels the 550 ms timer so normal dashboard scrolling never opens a menu.

**I turned every item off and now I get a toast.**

That's the tweak telling you the menu would be empty. Press `Cmd/Ctrl + Shift + M` and switch at least one item back on.

---

## Related

- [Editor row context menu](Editor-row-context-menu) — right-click inside the editor itself
- [Dashboard empty-space menu](Dashboard-empty-space-menu) — right-click blank dashboard space

**Next:** [Editor row context menu](Editor-row-context-menu) · [Back to Home](Home)
