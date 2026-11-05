# Chips: show after active for

> Mushroom chips with a `for:` duration stay hidden until their entity has held the target state that long. Chips without a duration key are untouched.

`Status: Stable` · `Default: Off` · Settings: `Cmd/Ctrl + Shift + M`

## Use it

Add any of these duration keys to a Mushroom chip (`mushroom-entity-chip`, `mushroom-template-chip`, `mushroom-conditional-chip`, `mushroom-light-chip`, and friends):

```yaml
type: custom:mushroom-chips-card
chips:
  - type: entity
    entity: climate.living_room
    state: cool
    for: 60
```

While `climate.living_room` hasn't been `cool` for 60 seconds, the chip gets `display: none`. Once the threshold passes, it reappears. Supported keys and shapes:

- Keys: `for:`, `active_for:`, `show_for:`, `duration:` (first one found wins).
- Durations: seconds as a number (`60`, `"60"`), `MM:SS` / `HH:MM:SS` (`"1:30"`), or a map (`{ minutes: 1, seconds: 30 }`, singular keys accepted).
- `state:` defaults to `on`; `state_not:` inverts. Either accepts a single state or a list.
- Conditional chips: every entry in `conditions:` must pass; entries without `for:` are plain state checks. `unavailable` / `unknown` never count.

The chip config is read from the chip's own `host._config` first, falling back to the parent `mushroom-chips-card`'s `_config.chips[index]` matched by sibling index in `.chip-container`. Re-renders re-hide automatically (debounced mutation rescan + one-shot wake timer for the earliest pending chip + 10 s backstop).

## Turn it on

It's off by default — fresh installs start clean and you switch on what you want. Updates never change your saved toggles. Press `Cmd/Ctrl + Shift + M` (or run `HATweaks.openSettings()` in the browser console) and switch on **Chips: show after active for**. There are no per-item switches — a chip opts in the moment it carries a parseable duration.

## FAQ

**Why is my chip still always visible?**

Either the duration didn't parse (check the shapes above — unparseable `for:` degrades to a plain state check or no rule at all) or the entity already held the state past the threshold (`last_changed` is the clock).

**Does it touch chips without `for:`?**

Never. No parseable duration means no rule, and the tweak leaves the element completely alone — zero impact until a duration key appears.

**How do I debug a rule?**

In the browser console:

```js
HATweaks.chipActiveFor.parseForDuration("1:30") // 90
HATweaks.chipActiveFor.isRuleMet(hass.states["climate.living_room"], { state: "cool", forSeconds: 60 }, Date.now())
```

**Why did my chip flash visible then hide?**

Mushroom re-creates chip elements on re-render. The tweak re-applies `display: none` on every scan, so a freshly rendered chip can paint one frame before the debounced (~150 ms) rescan hides it again.

---

## Related

- [Right-click = long press](Right-click-long-press) — instant hold actions on cards and tiles
- [FAQ](FAQ) — debugging with `HATweaks.chipActiveFor`

**Next:** [FAQ](FAQ) · [Back to Home](Home)
