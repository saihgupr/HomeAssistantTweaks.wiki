# Auto-collapse editor

> Open automations and scripts without scrolling past 20 expanded action blocks. Editors start collapsed, with a Collapse All / Expand All button in the toolbar.

`Status: Stable` · `Default: Off` · Settings: `Cmd/Ctrl + Shift + M`

## Use it

Just open any automation or script at `/config/automation/edit/*` or `/config/script/edit/*`. Triggers, conditions, and actions arrive collapsed, including after YAML-to-UI switches and after [editor row ops](Editor-row-context-menu) like Duplicate or Paste.

Click the toolbar button to flip everything at once:

- **Collapse All** when anything is expanded.
- **Expand All** when everything is already collapsed.

The button lives in the editor's `hass-subpage` toolbar and tracks the live state as you expand rows by hand.

## Turn it on

It's off by default — fresh installs start clean and you switch on what you want. Updates never change your saved toggles. Press `Cmd/Ctrl + Shift + M` (or run `HATweaks.openSettings()` in the browser console) and switch on **Auto-collapse editor**. There are no per-item switches — it's one toggle.

## FAQ

**Does it remember which rows I had open?**

No per-browser memory — it always opens collapsed. Row ops snapshot and restore around the action (collapse-only, never expand), so your manual expands survive Duplicate/Delete/YAML flips within the session.

**Why do brand-new (unsaved) rows stay expanded?**

New rows have no prior state to restore, so the initial pass skips `row._isNew`. Collapse them once with the toolbar button.

**Will it fight the sidebar / inline layout?**

No. It reads the panel's `expanded` in inline mode and the inner `ha-automation-row`'s `collapsed` in sidebar (`optionsInSidebar`) mode, searching deep through nested shadow roots either way.

---

## Related

- [Editor row context menu](Editor-row-context-menu) — row operations that preserve collapse state

**Next:** [Dashboard empty-space menu](Dashboard-empty-space-menu) · [Back to Home](Home)
