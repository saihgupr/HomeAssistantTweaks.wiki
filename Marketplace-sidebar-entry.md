# Marketplace sidebar entry

> A real, native sidebar item for the Marketplace (HA 2026.11+): visible in the sidebar and in Edit sidebar, synced across devices, admin-only.

`Status: Stable` · `Since: v1.11.0` · Setup: one `panel_custom` block (not a settings toggle)

## Why panel_custom

The Marketplace panel (`/marketplace`) ships with no sidebar info, and Home Assistant only lists backend-registered panels in the sidebar and in Edit sidebar. A JavaScript-injected item can never appear there, so this entry is a native `panel_custom` redirect: `marketplace-redirect.js` mounts for a split second and forwards to `/marketplace`.

## Set it up

1. Copy `marketplace-redirect.js` to `<config>/www/` (`deploy.sh` does this alongside `ha-tweaks.js`).
2. Add to `configuration.yaml`:

```yaml
panel_custom:
  - name: marketplace-redirect
    sidebar_title: Marketplace
    sidebar_icon: mdi:store
    url_path: 'marketplace-redirect'
    module_url: /local/marketplace-redirect.js
    require_admin: true
    config:
      target: /marketplace
```

3. Restart Home Assistant (panel registration needs a core restart, not a reload).
4. Hard-refresh (`Cmd/Ctrl + Shift + R`). The item appears in the sidebar and under Edit sidebar, where you can reorder or hide it like any built-in entry.

## Notes

- Admin-only (`require_admin: true`), matching the Marketplace itself — non-admin users never see it.
- No highlight sticks on the item: it forwards to the Marketplace panel immediately, the same as classic redirect panels.
- The redirect target defaults to `/marketplace` (HA 2026.11+). Override it with `config.target` if needed.

## FAQ

**I added the block and restarted, but there is no item.**

Check indentation (two spaces under `panel_custom:`), confirm the file serves at `http(s)://<ha>:8123/local/marketplace-redirect.js`, and confirm `configuration.yaml` passed Check configuration before the restart.

**Can I change the icon or title?**

Yes — `sidebar_title` and `sidebar_icon` are plain `panel_custom` fields. Any MDI icon works (default `mdi:store`).

---

## Related

- [Home](Home) — tweak index
- [FAQ](FAQ) — version checks and debugging

**Next:** [FAQ](FAQ) · [Back to Home](Home)
