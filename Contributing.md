# Contributing: Add a Tweak Page

Anyone can document a tweak. Pages are plain GitHub Wiki Markdown — no build step, no site generator.

## The 5-step flow

1. **Pick a tweak** — check the [All tweaks](Home) table so you don't duplicate an existing page.
2. **Copy the template** below into a new page.
3. **Name the file** exactly like the tweak title in Settings, in `Title-Case-With-Dashes.md` form (example: `My-Cool-Tweak.md`). Never rename an existing file — links depend on the slug.
4. **Link it** from both [Home](Home) (All tweaks table) and `_Sidebar.md` (the right section).
5. **Submit it** — paste your page content into a [new issue](https://github.com/saihgupr/HomeAssistantTweaks/issues) titled `Wiki: <Tweak Name>` and a maintainer will publish it.

## Page template

Copy everything below the line into your new page and fill in the brackets:

```md
# [Tweak Name]

> [One sentence: what it does and why it matters.]

`Status: [Stable | In progress]` · `Default: [On | Off]` · Settings: `Cmd/Ctrl + Shift + M`

## Use it

[How to trigger it, and how to dismiss it. Mention touch behavior if it applies.]

## Turn it on

It's [on | off] by default. Press `Cmd/Ctrl + Shift + M` (or run `HATweaks.openSettings()` in the browser console) and switch on **[Tweak Name, exactly as in Settings]**.

## Options

On the same page, under **[Tweak Name]**:

Option | What it does | Default
--- | --- | ---
**Item** | What toggling it changes | On

## FAQ

**[Most common "why doesn't it…?" question]**

[One-paragraph answer.]

## Related

- [Related tweak](Other-Page-Slug)

**Next:** [Next tweak](Other-Page-Slug) · [Back to Home](Home)
```

## Style rules

- Title (`# …`) matches the Settings toggle name exactly so search works.
- First line is a `>` quote — one sentence, no setup required to understand it.
- Status line uses exactly: `` `Status: …` · `Default: …` `` so the directory table stays accurate.
- Internal links are relative slugs in parentheses: `(My-Page)`, never full `github.com/...` URLs.
- Options table columns are always `Option | What it does | Default`.
- Keep code samples minimal and runnable (YAML or `HATweaks.*` console snippets only).
- No emojis, no HTML, no CSS, no JavaScript, no Jekyll front matter — GitHub Wiki Markdown only.
- No stale branding: `HATweaks`, `HA Tweaks`, `ha-tweaks.js`, `ha_tweaks_*`. The only exception is the v1.8.2 upgrade note.

## What reviewers check

- File name matches the Settings toggle name.
- Template sections all present in order: Use it / Turn it on / Options / FAQ / Related.
- Every `(Slug)` link resolves to an existing page.
- Added to the [Home](Home) All-tweaks table with the correct Status.
- Added to `_Sidebar.md` under the correct section.
- Facts verified against the current `ha-tweaks.js` behavior (defaults, routes, console helpers).

## Related

- [Home](Home)
- [FAQ](FAQ)

**Next:** [FAQ](FAQ) · [Back to Home](Home)
