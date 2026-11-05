# Drag to reorder sidebar

> Hold and drag sidebar items into the order you want. Mouse drags lift as soon as you move; touch lifts after a short hold. The order saves to Home Assistant itself, so it syncs across devices and matches Edit sidebar.

`Status: Stable` · `Default: Off` · `Since: v1.13.0` · Settings: `Cmd/Ctrl + Shift + M`

## Use it

1. Press `Cmd/Ctrl + Shift + M` and switch on **Drag to reorder sidebar**.
2. Hover a sidebar item and drag it up or down. A floating copy follows the pointer and an accent line shows where it will land.
3. Release. The list re-renders in the new order and saves.

On touch, hold an item for about a third of a second until it lifts, then drag. Moving before the hold completes scrolls the sidebar as usual, so normal navigation is untouched.

While a drag is active:

- Dragging near the top or bottom edge scrolls the list so you can reach items that are off screen.
- `Escape` cancels and leaves the order untouched.
- The item you are dragging fades back to make the insertion line easy to read.

## What can be reordered

Only the main navigation panels move: your dashboards, the Marketplace entry, and custom panels. The fixed block at the bottom (Settings, Notifications, your profile) stays put by design.

## Where the order is stored

The tweak writes the same payload Edit sidebar writes:

```
frontend/set_user_data -> key "sidebar" -> { panelOrder, hiddenPanels }
```

That means:

- The order follows your HA user, not the browser, so desktop and the Companion App agree.
- Edit sidebar and drag-to-reorder never disagree; each reads the order the other saved.
- Panels that are hidden stay hidden. Dragging only reorders what you can see, and previously hidden panels keep their place at the end of the list.
- No extra storage is introduced, so removing the tweak leaves your sidebar exactly as you arranged it.

## Requirements

Any current Home Assistant release. The tweak reads the sidebar's rendered list (`ha-list-nav` panel items) and only needs the same user-data API Edit sidebar already uses. If a future HA release changes the sidebar markup, the tweak logs a warning and does nothing rather than breaking the sidebar.

## FAQ

**It snaps back after I drop it.**

That is the save failing, not the drag. Check the console for `sidebar-drag save failed` and confirm the browser still has its websocket connection. The list re-renders from Home Assistant's saved order, so a failed save looks like a snap-back.

**Can I drag the Settings, Notifications, or Profile items?**

No. They are rendered in a fixed block outside the reorderable list, so the tweak deliberately leaves them alone.

**Why does holding an item do nothing on my phone?**

Hold still for about a third of a second before moving. If you move first, the gesture is treated as a scroll, which is what keeps normal sidebar scrolling working. If it still never lifts, confirm the tweak is switched on in settings.

**Does this cost anything when I am not dragging?**

No. The tweak uses delegated pointer handlers that return immediately unless a pointer is down on a sidebar item. There are no observers, no polling, and no idle timers; the only allocation is a temporary clone while a drag is in progress.

**How do I undo a change?**

Open Edit sidebar (hold the sidebar header) and reorder there, or use its reset option. Both write the same store, so either way is safe.

**Does it work in the Companion App?**

Yes. The order is per HA user, and the touch gesture is designed to coexist with scrolling.

---

## Related

- [Marketplace sidebar entry](Marketplace-sidebar-entry) — add the Marketplace to the sidebar in the first place
- [Home](Home) — tweak index

**Next:** [Marketplace sidebar entry](Marketplace-sidebar-entry) · [Back to Home](Home)
