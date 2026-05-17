# cross-browser-uniformity

A Claude Code / OpenCode skill that ensures web apps render identically across browser engines (Blink, WebKit, Gecko).

## What it does

- **Engine quirk reference** — SVG masks, CSS layout, forms, touch, typography, color, JS APIs
- **caniuse.com integration** — structured WebFetch lookup pattern with Safe/Conditional/Blocked classification
- **Pre-ship checklist** — organized by surface type (universal, SVG, layout, form, typography, motion)
- **Debugging workflow** — 6-step reproduce → identify → caniuse → repro → fix → retest loop
- **Target matrix template** — engine → browsers → priority

## Installation

```bash
cp -r cross-browser-uniformity ~/.config/opencode/agent-skills/skills/
```

## Trigger phrases

The skill activates on: cross-browser, "works on X but not Y", Safari bug, iOS Safari, Firefox issue, Android browser, mobile vs desktop rendering, polyfill, feature detection, browser compatibility, engine quirk.

## How to iterate

Skills are just markdown files. Edit `SKILL.md` directly. The skill auto-discovers from the directory on next session start.

## License

MIT
