# Marketplace sidebar entry

> Adds a native Marketplace row to the main sidebar. No `panel_custom`, no restart, admin-only.

`Status: Stable` · `Since: v1.18.19` · Settings: `T`

## Turn it on

Press `T` (or run `HATweaks.openSettings()` in the browser console) and switch on **Marketplace sidebar entry**. The row appears in the sidebar immediately.

## Notes

- Admin-only, matching the Marketplace itself. Non-admin users never see it.
- Opens `/marketplace` (Home Assistant 2026.11 or newer).
- The row is a normal sidebar item, so it appears in Edit sidebar and can be reordered or hidden like any built-in entry.
- No `configuration.yaml` changes and no restart.
- The old `panel_custom` redirect and `marketplace-redirect.js` were removed in v1.18.19. Remove that block and file if you still have them.

## FAQ

**I switched it on but there is no row.**

Check that you are an admin, that Home Assistant is 2026.11 or newer, and that the tweak is on in settings (`T`). The row is hidden for non-admin users by design.

**Can I change the icon or title?**

No. It uses Home Assistant's own Marketplace title and icon.

**Why did my old panel_custom item disappear?**

The native redirect was replaced by this tweak in v1.18.19. Remove the old `panel_custom` block and `marketplace-redirect.js`, then switch the tweak on. The old setup no longer works.

---

## Related

- [Home](Home) — tweak index
- [FAQ](FAQ) — version checks and debugging

**Next:** [FAQ](FAQ) · [Back to Home](Home)
