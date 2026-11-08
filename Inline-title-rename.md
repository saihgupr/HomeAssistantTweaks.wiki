# Inline title rename

> Rename an automation or script by clicking its name in the editor header. No dialog, no menu, no detour.

`Status: Stable` · `Default: Off on fresh installs` · Settings: `T`

## Use it

1. Open an automation or script at `/config/automation/edit/*` or `/config/script/edit/*`.
2. Click the name in the editor header. The name becomes an editable field with the caret where you clicked.
3. Type the new name.

- **Enter** or clicking away commits the change.
- **Escape** cancels and restores the old name.
- The editor's dirty state and Save button update as you type, so the normal Save action persists it.

## Turn it on

Press `T` (or run `HATweaks.openSettings()` in the browser console) and switch on **Rename by clicking the title**. There are no per-item switches.

## FAQ

**Does it rename the entity or only the display name?**

It updates the automation or script `alias`, the same value the native Rename action changes. Entity IDs are untouched.

**Why did the Save button not appear until I typed?**

The editor only becomes dirty when the name actually changes. Opening the field and leaving it alone is not a change.

**Does it work in YAML mode?**

The title field is part of the editor header, so it works in both UI and YAML views.

---

## Related

- [Auto-collapse editor](Auto-collapse-editor) — the editor opens collapsed
- [Version history in editors](Version-history-in-editors) — step through saved versions without leaving the editor

**Next:** [Version history in editors](Version-history-in-editors) · [Back to Home](Home)
