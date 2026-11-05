# Dashboard empty-space menu

> Right-click (or long-press on touch) empty dashboard space to draft a New Automation or New Script, in place.

`Status: Stable` · `Default: Off` · Settings: `Cmd/Ctrl + Shift + M`

## Use it

Right-click blank Lovelace canvas — the view background between cards. On touch, press and hold about 550 ms without scrolling.

- **New Automation:** opens `/config/automation/edit/new` in place (no full page reload).
- **New Script:** opens `/config/script/edit/new` in place.
- **Close it:** click outside the menu, right-click the backdrop, or press **Escape**.

It only fires on genuinely empty space: cards, entity rows, buttons, inputs, headers, sidebars, dialogs, and the tweak's own UI are left alone, as are automation/script entity rows (those belong to the [Automation + script context menu](Automation-script-context-menu)).

## Turn it on

It's off by default — fresh installs start clean and you switch on what you want. Updates never change your saved toggles. Press `Cmd/Ctrl + Shift + M` (or run `HATweaks.openSettings()` in the browser console) and switch on **Dashboard empty-space menu**.

## Options

On the same page, under **Dashboard empty-space menu**:

Option | What it does | To begin with
--- | --- | ---
**New Automation** | Opens the new-automation editor in place | On
**New Script** | Opens the new-script editor in place | On

## FAQ

**Why doesn't right-click do anything on a card?**

You're not on empty space. Cards and rows have their own handlers ([Right-click = long press](Right-click-long-press) and the automation menu). Aim for the gaps between cards.

**Why doesn't the menu open while I'm scrolling on touch?**

Moving your finger more than ~10 px, or any scroll, cancels the timer. Lift, then press-and-hold still on the background.

---

## Related

- [Automation + script context menu](Automation-script-context-menu) — right-click automation and script rows
- [Right-click = long press](Right-click-long-press) — right-click cards and tiles

**Next:** [Right-click = long press](Right-click-long-press) · [Back to Home](Home)
