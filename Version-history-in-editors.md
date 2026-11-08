# Version history in editors

> Browse Version Control commits inside the native automation and script editor. Preview an old version in place, then save to restore it.

`Status: Stable` · `Default: Off` · `Requires: Home Assistant Version Control add-on` · Settings: `T`

## Requirements

This tweak talks to the [Home Assistant Version Control](https://github.com/saihgupr/HomeAssistantVersionControl) add-on through Supervisor ingress. It stays visible in Settings when the add-on is not installed and shows a note explaining the requirement.

Admins only. The toggle is hidden for non-admin users.

## Use it

1. Open an automation or script in the editor.
2. A history button appears in the editor toolbar. Click it to load the version list.
3. Use the arrows to step through commits. The editor updates live and the version bar switches to the add-on's amber preview style.
4. Click the date badge to open the full commit history modal. It supports search and per-commit preview.
5. Press Home Assistant's normal Save action to persist the version you are previewing. An unsaved-changes guard asks before replacing your current edits.

The same navigation works in the UI editor and the YAML editor. Previewing a version in YAML calls `ha-yaml-editor.setValue()`, so the visible code changes too.

## Turn it on

Press `T` and switch on **Version history in editors**. It is off by default.

If the toolbar button does not appear, confirm the Version Control add-on is installed and running, then reload the page. The tweak retries its ingress connection after a short cooldown instead of caching a failure forever.

## FAQ

**Does it restore the version automatically?**

No. Preview is read-only until you save. Saving persists the selected version through Home Assistant's own editor save path.

**What happens to unsaved edits when I preview an old version?**

You get a confirm step before the editor is replaced. Save or discard your work first if you want to keep it.

**Why is the button missing?**

Either the tweak is off, you are not an admin, or the Version Control add-on is not installed. Check `HATweaks.vcClient` and `HATweaks.editorVersionHistory` in the browser console for diagnosis.

---

## Related

- [Home Assistant Version Control](https://github.com/saihgupr/HomeAssistantVersionControl) — the add-on that stores the history
- [Auto-collapse editor](Auto-collapse-editor) — collapse state survives version previews

**Next:** [FAQ](FAQ) · [Back to Home](Home)
