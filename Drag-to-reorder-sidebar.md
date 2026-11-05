# Drag to reorder sidebar

> Hold and drag sidebar items into the order you want. Mouse drags lift as soon as you move; touch lifts after a short hold. The order saves to Home Assistant itself, so it syncs across devices and matches Edit sidebar.

`Status: Stable` · `Default: Off` · `Since: v1.13.0` · Settings: `Cmd/Ctrl + Shift + M`

## Use it

1. Press `Cmd/Ctrl + Shift + M` and switch on **Drag to reorder sidebar**.
2. Hover a sidebar item and drag it up or down. A floating copy follows the pointer and a line shows where it will land.
3. Release. The list re-renders in the new order and saves.

On touch, hold an item for about a third of a second until it lifts, then drag. Moving before the hold completes scrolls the sidebar as usual, so normal navigation is untouched.

## What can be reordered

Only the main navigation panels move: your dashboards, the Marketplace entry, and custom panels. The fixed block at the bottom (Settings, Notifications, your profile) stays put by design, and the Home dashboard keeps its slot unless you move it.

## Where the order is stored

The tweak writes the same payload Edit sidebar writes:

```
frontend/set_user_data -> key "sidebar" -> { panelOrder, hiddenPanels }
```

That means:

- The order follows your HA user, not the browser, so desktop and the Companion App agree.
- Edit sidebar and drag-to-reorder never disagree; each reads the order the other saved.
- Panels that are hidden stay hidden. Dragging only reorders what you can see, and previously hidden panels keep their place at the end of the list.

## FAQ

**It snaps back after I drop it.**

That is the save failing, not the drag. Check the console for `sidebar-drag save failed` and confirm the browser still has its websocket connection. The list re-renders from Home Assistant's saved order, so a failed save looks like a snap-back.

**Can I drag the Settings, Notifications, or Profile items?**

No. They are rendered in a fixed block outside the reorderable list, so the tweak deliberately leaves them alone.

**Does this cost anything when I am not dragging?**

No. The tweak uses delegated pointer handlers that return immediately unless a pointer is down on a sidebar item. There are no observers, no polling, and no idle timers; the only allocation is a temporary clone while a drag is in progress.

**How do I undo a change?**

Open Edit sidebar (hold the sidebar header) and reorder there, or use its reset option.

---

## Related

- [Marketplace sidebar entry](Marketplace-sidebar-entry) — add the Marketplace to the sidebar in the first place
- [Home](Home) — tweak index

**Next:** [Marketplace sidebar entry](Marketplace-sidebar-entry) · [Back to Home](Home)
