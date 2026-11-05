# Home Assistant Tweaks

Small, native-feeling quality-of-life mods for Home Assistant's frontend. Turn them on and off with `Cmd/Ctrl + Shift + M`, or with `HAMods.openSettings()` in the browser console.

Toggles sync per HA user across desktop and the Companion App (server `frontend user_data` + instant `localStorage` cache).

## Context menus

Mod | What it does
--- | ---
[Automation + script context menu](Automation-script-context-menu) | Right-click (or long-press) an automation or script row for Edit / Delete
[Editor row context menu](Editor-row-context-menu) | Right-click a trigger, condition, or action inside the editor for Duplicate, Copy, Cut, YAML toggle, Disable, Run, Delete
[Dashboard empty-space menu](Dashboard-empty-space-menu) | Right-click blank dashboard space for New Automation / New Script

## Editor

Mod | What it does
--- | ---
[Auto-collapse editor](Auto-collapse-editor) | Opens automation/script editors collapsed, plus a Collapse All / Expand All toolbar button

## Lovelace

Mod | What it does
--- | ---
[Right-click = long press](Right-click-long-press) | Right-click a card, tile, badge, or entity row to fire its hold action instantly
[Chips: show after active for](Chips-show-after-active-for) | Mushroom chips with a `for:` duration stay hidden until their entity holds state that long

## Adding a page

Start a page titled exactly as the mod is in Settings, paste in [the DiaTweaks-style template](#template) below, and link it from `_Sidebar.md` and a row above.

### Template

```md
One or two sentences on what it does.

## Use it

How to trigger it, and how to dismiss it.

## Turn it on

It's on by default. Press `Cmd/Ctrl + Shift + M` and switch on **Title, as in Settings**. Or run `HAMods.openSettings()` in the browser console.

## Options

On the same page, under the mod name:

Option | What it does | To begin with
--- | --- | ---
**Item** | What toggling it changes | On
```
