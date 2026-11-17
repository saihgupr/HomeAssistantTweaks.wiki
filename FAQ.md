# FAQ

> Fast answers to the most common "why doesn't it…?" moments. Tweak-specific detail lives on each guide page.

`Docs for v1.21.0` · Settings: `T` · Console: `HATweaks.openSettings()`

---

<details>
<summary><b>How do I confirm which version the browser is actually running?</b></summary>

Press `T` — the settings header shows `Home Assistant Tweaks vX.Y`. That is the source of truth, not the loader URL in your config. You can also run `HATweaks.version` in the console.

</details>

<details>
<summary><b>Do I need to reload or edit YAML to toggle something?</b></summary>

No. Press `T`, flip the switch, and it takes effect immediately. Toggles persist per HA user and sync across desktop and the Companion App.

</details>

<details>
<summary><b>It says "No UI ID" on Edit/Delete. Why?</b></summary>

That entry is YAML-defined without a UI id, so Home Assistant itself cannot open it in the visual editor. Give it an `id:` in YAML to enable editing. See [Automation + script context menu](Automation-script-context-menu).

</details>

<details>
<summary><b>Will this break when Home Assistant updates?</b></summary>

Each tweak is fault-isolated in a central `TweakRegistry`: if an upstream DOM change breaks one tweak, it logs a warning and steps aside. The frontend and other tweaks keep working. Report breakage via [issues](https://github.com/saihgupr/HomeAssistantTweaks/issues) with the debug flag below.

</details>

<details>
<summary><b>Does it work in the Companion App?</b></summary>

Yes. Toggles sync per user, and press-and-hold touch gestures are supported on iOS and Android. A press must hold ~550 ms without moving more than ~10 px — scrolling cancels it so menus never hijack a swipe.

</details>

<details>
<summary><b>I turned every menu item off and now I get a toast. Why?</b></summary>

That tweak is telling you its menu would be empty. Re-open settings (`T`) and switch at least one item back on.

</details>

<details>
<summary><b>How do I collect debug logs for an issue?</b></summary>

Run this in the browser console, reproduce the problem, then copy the `[HA Tweaks …]` lines:

```js
localStorage.ha_tweaks_debug = '1';
```

Disable with `delete localStorage.ha_tweaks_debug`. Other helpers: `HATweaks.openSettings()`, `HATweaks.syncStatus()`.

</details>

<details>
<summary><b>I upgraded from v1.8.2 (HA Mods) and nothing loads. What changed?</b></summary>

The file was renamed to `ha-tweaks.js`. Point `extra_module_url` at the loader instead: `/local/ha-tweaks-loader.js` (manual) or `/hacsfiles/HomeAssistantTweaks/ha-tweaks-loader.js` (HACS), then restart Home Assistant once. The loader imports the current build, so future updates only need a page reload. Your toggles migrate automatically, and `HAMods` still works as a console alias for `HATweaks`.

</details>

<details>
<summary><b>How do I reorder the sidebar?</b></summary>

Switch on **Drag to reorder sidebar** in settings, then drag any main-navigation item up or down. Mouse lifts as soon as you move; touch lifts after a short hold. The order saves to Home Assistant's own sidebar user data, so it syncs across devices and matches Edit sidebar. See [Drag to reorder sidebar](Drag-to-reorder-sidebar).

</details>

<details>
<summary><b>Does the automation menu work in quick search?</b></summary>

Yes. Press `E` or `Ctrl+K`, then right-click an automation or script result. It uses the same settings toggle and the same Edit/Delete actions. Dismissing the menu keeps the search open; picking Edit or Delete closes the search first. See [Automation + script context menu](Automation-script-context-menu).

</details>

<details>
<summary><b>Does the menu work inside an entity popup?</b></summary>

Yes, for automations and scripts. Open one (click its card, table row, or name), then right-click or long-press anywhere in the popup to get Edit and Delete without leaving the page. It is part of the same **Automation + script context menu** toggle and uses the same Edit / Delete switches, so switching the tweak off, or either item off, removes it from the popup too. Popups for other entity types keep the browser's own right-click menu. See [Automation + script context menu](Automation-script-context-menu).

</details>

<details>
<summary><b>What do the arrow keys do in search and in the popup?</b></summary>

Left arrow deletes and right arrow edits the automation or script you are looking at. In quick search it acts on the highlighted result, with a small hint under the results showing both; in the entity popup it acts on the entity shown. Both follow the Edit and Delete switches, and the **Arrow keys in search and popup** row in settings turns the shortcuts off without touching the right-click menu. See [Automation + script context menu](Automation-script-context-menu).

</details>

<details>
<summary><b>How do I get the Marketplace into the sidebar?</b></summary>

Press `T`, switch on **Marketplace sidebar entry**, and the row appears in the sidebar. No `panel_custom` block, no `marketplace-redirect.js`, and no restart. It is admin-only. See [Marketplace sidebar entry](Marketplace-sidebar-entry).

</details>

---

## Still stuck?

- Check the FAQ section at the bottom of your tweak's guide page.
- Open an [issue](https://github.com/saihgupr/HomeAssistantTweaks/issues) with: HA version, tweak name, expected vs actual, and debug-log lines.

## Related

- [Home](Home)
- [Contributing](Contributing)

**Next:** [Contributing](Contributing) · [Back to Home](Home)
