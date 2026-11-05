# Editor row context menu

> Right-click (or long-press on touch) a trigger, condition, or action row inside the automation/script editor for Duplicate, Copy, Cut, YAML toggle, Disable, Run, and Delete.

`Status: Stable` · `Default: Off` · Settings: `Cmd/Ctrl + Shift + M`

## Use it

Inside `/config/automation/edit/*`, `/config/script/edit/*`, or `/config/blueprint/edit/*`, right-click any trigger, condition, or action row. On touch, press and hold about 550 ms without moving your finger.

- **Duplicate:** inserts a copy directly below, keeping the source row's collapsed state.
- **Copy:** copies the row (`⌘/Ctrl+C` hint). Paste appears only when the clipboard holds a compatible row.
- **Paste:** inserts the copied row below this one (`⌘/Ctrl+V` hint), inheriting the copied collapse state.
- **Cut:** copies, then removes the row (`⌘/Ctrl+X` hint).
- **Edit in YAML / Edit in visual editor:** flips that single row between YAML and visual mode.
- **Disable / Enable:** toggles the row's `enabled: false` flag.
- **Run action:** runs that action only (actions only).
- **Delete:** removes the row (`⌘/Ctrl+Del` hint).
- **Close it:** click outside the menu, right-click the backdrop, or press **Escape**.

This menu wins over the [Automation + script context menu](Automation-script-context-menu) inside the editor. Right-clicks in text inputs, the code editor, dialogs, and dropdowns pass through untouched. Collapse states are snapshot before and restored after every op (collapse-only, never expand), so Duplicate/Paste/YAML flips don't blow open the rest of the editor.

## Turn it on

It's off by default — fresh installs start clean and you switch on what you want. Updates never change your saved toggles. Press `Cmd/Ctrl + Shift + M` (or run `HATweaks.openSettings()` in the browser console) and switch on **Editor row context menu**.

## Options

On the same page, under **Editor row context menu**:

Option | What it does | To begin with
--- | --- | ---
**Duplicate** | Copies the row below itself | On
**Copy** | Copies the row to the clipboard | On
**Paste** | Shows only when a compatible row is on the clipboard | On
**Cut** | Copies, then deletes the row | On
**YAML toggle** | Flips the row between YAML and visual mode | On
**Enable toggle** | Shows Disable on enabled rows, Enable on disabled ones | On
**Run action** | Actions only; runs just that step | On
**Delete** | Removes the row | On

## FAQ

**Why does it say "Save this automation first, then try again"?**

Duplicate/Cut/Delete fall back to the config API, which needs a saved `config/automation/<id>` or `config/script/<id>`. New unsaved editors (`.../edit/new`) have nothing to write to yet.

**Why "Nested rows change from the row's own menu for now"?**

Building-block children resolve their index inside their parent, not the top-level list. Use the nested row's own right-click menu for those.

**Why did everything stay collapsed after Duplicate?**

That's the point. The tweak snapshots all rows and panels first and restores them collapse-only afterward; unknown states are never touched, and the new row inherits its source's state.

---

## Related

- [Automation + script context menu](Automation-script-context-menu) — right-click rows outside the editor
- [Auto-collapse editor](Auto-collapse-editor) — collapsed editors and the toolbar button

**Next:** [Auto-collapse editor](Auto-collapse-editor) · [Back to Home](Home)
