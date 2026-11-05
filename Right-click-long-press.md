# Right-click = long press

> Right-click a Lovelace card, tile, badge, or entity row to fire its hold action instantly — usually more-info — instead of waiting ~500 ms for click-and-hold.

`Status: Stable` · `Default: Off` · Settings: `Cmd/Ctrl + Shift + M`

## Use it

Right-click anything in a Lovelace view that has a `hold_action`: cards, tiles, entity rows, badges, buttons-row buttons, picture elements.

- If the element defines a `hold_action`, that action fires (navigate, toggle, call-service, more-info, whatever you configured).
- If it has a tap target but no hold action, the entity's more-info dialog opens instead.
- If there's nothing to act on, the browser menu is left alone.

Touch behavior is unchanged — long-press still works as before. Real right-click / Ctrl-click only; keyboard context-menu keys (Shift+F10) and assistive tech stay native. Text fields, inputs, dialogs, and the tweak's own menus are never intercepted. Where the [Automation + script context menu](Automation-script-context-menu) or [Dashboard empty-space menu](Dashboard-empty-space-menu) owns the target, this tweak yields.

## Turn it on

It's off by default — fresh installs start clean and you switch on what you want. Updates never change your saved toggles. Press `Cmd/Ctrl + Shift + M` (or run `HATweaks.openSettings()` in the browser console) and switch on **Right-click = long press**. There are no per-item switches.

## FAQ

**Why does right-click still show the browser menu on some cards?**

That card has no action handler and no resolvable entity under the cursor, so there's nothing to fire. The tweak steps aside instead of swallowing your menu.

**Why does it fire the inner tile, not the whole card?**

Nested controls resolve at the cursor: a tile icon inside its tile behaves like its own hold, not the outer card's. Delegated containers (picture elements) resolve the same way.

**Why nothing after I long-pressed on iOS?**

iOS fires a synthetic `contextmenu` after a long-press, which already did its thing. The tweak ignores context menus within ~1.5 s of a real touch so you don't get a double fire.

---

## Related

- [Dashboard empty-space menu](Dashboard-empty-space-menu) — right-click blank dashboard space
- [Chips: show after active for](Chips-show-after-active-for) — duration-gated Mushroom chips

**Next:** [Chips: show after active for](Chips-show-after-active-for) · [Back to Home](Home)
