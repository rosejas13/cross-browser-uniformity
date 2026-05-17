---
name: cross-browser-uniformity
description: Ensures web apps render identically across browser engines (Blink, WebKit, Gecko). Use when the user mentions cross-browser testing, Safari bugs, iOS rendering, Android Chrome issues, Firefox differences, "looks different on my phone", "works on Chrome but not Safari", browser-specific visual inconsistency, engine quirks, "find out why this is broken on", or any rendering divergence between browsers/devices. Use before shipping any frontend change. Triggers on "cross-browser", "works on X but not Y", "Safari bug", "iOS Safari", "Firefox issue", "Android browser", "mobile vs desktop rendering", "polyfill", "feature detection", and "browser compatibility".
---

# Cross-Browser Uniformity

Ensures web applications render and behave identically across the three major browser engine families: Blink (Chrome, Edge, Opera, Samsung Internet, Vivaldi, AOSP WebView), WebKit (Safari, all iOS browsers), and Gecko (Firefox, Firefox Android).

## How It Works

1. Identify the browser support matrix for the project (which engines and versions).
2. Audit the codebase for known engine-specific failure points.
3. Apply fixups rule-by-rule, preferring standards-compliant approaches over engine hacks.
4. Verify the fix targets the root cause (engine behavior) rather than symptoms (specific browser).
5. Produce a compatibility report listing every fix applied and any remaining known gaps.

## Core Principle

**Feature detection, never UA sniffing.** An engine's behavior is what matters, not its name. Use `@supports`, JavaScript feature checks, and progressive enhancement. Reserve UA parsing for the rare cases where behavior diverges on identical feature support (e.g., SVG mask `href` resolution).

---

## Engine Quirk Reference

### SVG Rendering

#### SVG `<use>` inside `<mask>` — href resolution
**Engines:** WebKit (Safari/iOS)
**Symptom:** `<use>` elements inside `<mask>` fail to resolve `href`. Referenced shapes don't appear in the mask, causing masking to silently fail.
**Root cause:** WebKit's SVG `<use>` shadow-DOM implementation resolves `href` differently inside mask contexts. `xlink:href` is resolved correctly.
**Fix:** Always provide both attributes on `<use>` elements inside `<mask>`:
```html
<use href="#shape-id" xlink:href="#shape-id" ... />
```
In JSX:
```tsx
<use href="#shape-id" xlinkHref="#shape-id" ... />
```
Also add the XLink namespace to the root `<svg>`:
```tsx
<svg xmlnsXlink="http://www.w3.org/1999/xlink" ...>
```
**Verification:** Inspect the rendered page on iOS Safari. Masks should resolve identically to Chrome.

#### SVG `foreignObject` — sizing and positioning
**Engines:** All (varies)
**Symptom:** `foreignObject` content sizes differently across engines. Safari often reports zero dimensions until forced.
**Fix:** Always set explicit `width` and `height` on `foreignObject`. Set `overflow: visible` on the foreignObject. Avoid `transform` on the foreignObject parent; nest inside a transformed `<g>` instead.

#### SVG `stroke-width` inheritance through `<use>`
**Engines:** All (varies)
**Symptom:** When a `<use>` element references a shape without explicit `stroke-width`, the inherited value from group context may not propagate through `<use>` shadow DOM consistently.
**Fix:** Set `stroke-width` explicitly on the referenced `<path>`/`<rect>`/`<circle>` in `<defs>`, or on the `<use>` element. Never rely on inheritance through `<use>`.

#### SVG `currentColor` in `<use>` shadow DOM
**Engines:** Gecko (Firefox)
**Symptom:** `currentColor` on a referenced element inside `<defs>` may not resolve to the `<use>` element's `color` context on Firefox. It resolves to the initial `currentColor` value instead.
**Fix:** Apply `color` or `stroke`/`fill` explicitly on the `<use>` element rather than on the referenced definition.

### CSS Layout

#### `100vh` vs `dvh` — mobile browser chrome
**Engines:** All (mobile)
**Symptom:** `100vh` includes space covered by mobile browser UI (address bar, toolbar). Content at the bottom is hidden behind browser chrome. Safari iOS is the worst offender — `100vh` includes the area behind the bottom toolbar even when collapsed.
**Fix:** Use `dvh` (dynamic viewport height) for full-height layouts:
```css
height: 100dvh; /* or min-height: 100dvh */
```
Provide `100vh` as fallback for older browsers:
```css
height: 100vh;
height: 100dvh;
```
**Caveat:** `dvh` changes as browser chrome shows/hides, causing layout shifts on scroll. For fixed-position elements (bottom nav, drawers), prefer `env(safe-area-inset-bottom)`.

#### `safe-area-inset-*` — notched devices
**Engines:** All (mobile)
**Symptom:** Content renders under notches, camera cutouts, or the home indicator bar on iOS.
**Fix:** Add `viewport-fit=cover` to the viewport meta tag, then use safe-area padding:
```html
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
```
```css
padding-bottom: env(safe-area-inset-bottom, 0px);
padding-top: env(safe-area-inset-top, 0px);
```

#### `scrollbar-gutter: stable` — layout shift on scrollbar
**Engines:** Blink only (Chrome 94+, Edge 94+)
**Symptom:** When a modal opens and `overflow: hidden` is set on `<body>`, the scrollbar disappears, shifting content by the scrollbar width. Users perceive a layout jump.
**Fix:** Reserve scrollbar space:
```css
html {
  scrollbar-gutter: stable;
}
```
**Fallback:** For Safari/Firefox, calculate scrollbar width in JS and apply `padding-right` on modal open. Or use `overflow: overlay` (deprecated but widely supported).

#### `overscroll-behavior` — pull-to-refresh conflicts
**Engines:** Blink, WebKit
**Symptom:** Pull-to-refresh gesture on mobile Chrome/Safari conflicts with custom scroll containers or drag interactions. On iOS Safari, `overscroll-behavior: none` does not prevent the rubber-band effect on the root.
**Fix:** Apply to scrollable containers:
```css
overscroll-behavior: contain;
```
For iOS Safari root rubber-banding, use `position: fixed` on the body or a touch event handler with `preventDefault()` on the first `touchmove` (only if necessary — this hurts scroll performance).

### Forms and Inputs

#### Input appearance normalization
**Engines:** All
**Symptom:** Search inputs, date inputs, number inputs render with engine-specific styling (clear buttons, spinners, calendar icons). Checkboxes and radios vary in size and rendering.
**Fix:** Normalize at the reset level:
```css
input, select, textarea, button {
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
}
```
Re-apply only the needed native styling per element. For checkboxes/radios that should remain native, only normalize text inputs.

#### `autofill` background override
**Engines:** WebKit, Blink
**Symptom:** Browsers apply a yellow/blue background to autofilled inputs. `background: none` is ignored — the engine overrides it.
**Fix:** Use a box-shadow trick to paint over the autofill background:
```css
input:-webkit-autofill {
  -webkit-box-shadow: 0 0 0 1000px var(--color-surface) inset;
  -webkit-text-fill-color: var(--color-text);
}
input:autofill {
  box-shadow: 0 0 0 1000px var(--color-surface) inset;
}
```

#### iOS zoom on input focus
**Engines:** WebKit (iOS Safari)
**Symptom:** iOS Safari auto-zooms when focusing an input with `font-size` < 16px, making the page unusable.
**Fix:** Either set `font-size: 16px` (or larger) on the input, or disable zoom:
```html
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1" />
```
The `maximum-scale=1` approach hurts accessibility (prevents user pinch-zoom). Prefer the 16px font-size fix.

### Touch and Pointer

#### `:hover` sticky on mobile
**Engines:** WebKit (iOS Safari < 17.4), some older Android browsers
**Symptom:** `:hover` styles persist after a tap on iOS Safari. A button tapped once retains its hover color until another element is tapped.
**Fix:** Wrap `:hover` styles in a `@media (hover: hover)` query:
```css
@media (hover: hover) {
  .btn:hover {
    background: var(--color-primary-hover);
  }
}
```
This ensures hover only applies on devices with a true hover-capable pointer.

#### `click` event 300ms delay
**Engines:** WebKit (legacy iOS), some older Android browsers
**Symptom:** 300ms delay between tap and click event.
**Fix:** Add to viewport meta:
```html
<meta name="viewport" content="width=device-width, initial-scale=1" />
```
(Already standard; the `width=device-width` directive disables the delay on modern mobile browsers.)

#### Touch-action conflicts
**Engines:** All
**Symptom:** Custom pan/zoom gestures conflict with browser default gestures.
**Fix:** Use CSS `touch-action` to declare which gestures your element handles:
```css
.gesture-area {
  touch-action: none; /* custom gestures, no browser defaults */
}
.scrollable-area {
  touch-action: pan-y; /* vertical scroll only */
}
```

### Typography and Fonts

#### Font weight rendering
**Engines:** All (varies)
**Symptom:** The same `font-weight: 500` renders visibly different thickness on macOS Safari (Core Text) vs Chrome Windows (DirectWrite) vs Firefox (Cairo/harfbuzz). Dark mode amplifies the difference.
**Fix:** Not completely fixable — it's a rendering difference. Mitigate by:
- Using variable fonts when possible (they define exact weight axes)
- Avoiding weight values between 400 and 500 (the range of highest divergence)
- Testing on macOS Safari + Chrome Windows at minimum
- Setting `-webkit-font-smoothing: antialiased` (macOS) and `-moz-osx-font-smoothing: grayscale` (Firefox macOS)

#### `@font-face` `unicode-range` and subsetting
**Engines:** WebKit (Safari)
**Symptom:** Safari may ignore `unicode-range` for certain Unicode blocks, downloading the full font. Or it may not request the font at all if only a few characters from a declared range appear.
**Fix:** Explicitly cover all used Unicode ranges. Avoid overly broad ranges. Test with actual content.

#### System font stack
**Engines:** All
**Symptom:** System font metrics differ. `-apple-system` on macOS renders tighter than `system-ui` on Windows.
**Fix:** Include the full platform stack:
```css
font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
```
For a more unified look, ship a web font. For performance, accept the platform variance.

### Color and Media

#### `prefers-color-scheme` FOUC
**Engines:** All
**Symptom:** Flash of wrong theme on load — the page renders light, then snaps to dark. Worse on slow connections.
**Fix:** Inline a blocking script in `<head>` that sets a `dark` class before paint:
```html
<script>
  (function() {
    var t = localStorage.getItem('theme');
    if (t === 'dark' || (!t && matchMedia('(prefers-color-scheme: dark)').matches)) {
      document.documentElement.classList.add('dark');
    }
  })();
</script>
```
Provide a `<noscript>` fallback with a default `<style>` block.

#### System colors in forced-colors mode
**Engines:** Blink, Gecko (Windows High Contrast Mode)
**Symptom:** Custom colors including CSS custom properties are overridden by system colors. `background`, `color`, `border-color` all become system values.
**Fix:** Use system color keywords for critical UI in forced-colors mode:
```css
@media (forced-colors: active) {
  .button { border: 2px solid ButtonText; }
  .link { color: LinkText; }
}
```

### JavaScript and APIs

#### `ResizeObserver` loop errors
**Engines:** Blink (Chrome)
**Symptom:** Chrome logs "ResizeObserver loop completed with undelivered notifications" when a resize callback modifies DOM dimensions. This is a non-fatal info in Chrome but can flood logs.
**Fix:** Wrap the callback in `requestAnimationFrame`:
```js
const observer = new ResizeObserver(entries => {
  requestAnimationFrame(() => {
    // handle resize
  });
});
```

#### `structuredClone` support
**Engines:** All modern, missing in older versions
**Symptom:** `structuredClone` is not available in Safari < 15.4 or Chrome < 98.
**Fix:** Use a polyfill or fallback to `JSON.parse(JSON.stringify(...))` for simple data. Check with:
```js
if (typeof structuredClone === 'function') { ... }
```

#### `CSS.supports()` vs `@supports`
**Engines:** All (minor differences)
**Symptom:** Some older browsers support `@supports` in CSS but not `CSS.supports()` in JS, and vice versa.
**Fix:** Use both. CSS `@supports` for style fallbacks, JS `CSS.supports()` for programmatic feature gates. Check both if targeting older engines.

---

## Pre-Ship Checklist

Before shipping any frontend change, verify these conditions across the target matrix:

### Universal (every change)
- [ ] No `@supports` feature exists without a fallback
- [ ] `:hover` styles are gated behind `@media (hover: hover)` if they cause stickiness
- [ ] Inputs use `font-size: 16px` or larger (prevents iOS zoom)
- [ ] `appearance: none` is normalized on form elements
- [ ] No fixed-position elements use `height: 100vh` without safe-area consideration

### SVG changes
- [ ] `<use>` elements inside `<mask>` carry both `href` and `xlink:href`
- [ ] Root `<svg>` declares `xmlnsXlink` namespace
- [ ] `stroke-width` is explicit (not inherited through `<use>`)
- [ ] `currentColor` is set on `<use>`, not only on the referenced definition

### Layout changes
- [ ] `scrollbar-gutter: stable` or JS scrollbar compensation is applied
- [ ] Full-height elements use `dvh` with `vh` fallback
- [ ] Safe-area insets are applied for notched devices
- [ ] No `overflow: hidden` on `<body>` without scrollbar compensation

### Form changes
- [ ] Autofill overrides are in place (`-webkit-box-shadow` trick)
- [ ] Custom checkboxes/radios preserve accessibility semantics (`role`, `aria-checked`)

### Typography changes
- [ ] Font weights tested at least on macOS Safari + Chrome Windows
- [ ] System font stack includes all platform variants
- [ ] `prefers-color-scheme` FOUC prevention script is in `<head>`

### Motion changes
- [ ] `prefers-reduced-motion: reduce` disables all transitions/animations
- [ ] Scroll-driven animations have a static fallback (not yet supported in Firefox)

---

## Target Matrix Template

When beginning a cross-browser task, first establish the target matrix:

```
| Engine   | Browsers                                    | Priority |
|----------|----------------------------------------------|----------|
| Blink    | Chrome 100+, Edge 100+, Samsung Internet 18+ | P0       |
| WebKit   | Safari 16+, iOS Safari 16+                   | P0       |
| Gecko    | Firefox 120+                                 | P1       |
```

Adjust versions based on analytics or stated requirements. "P0" means every bug found is a blocking issue. "P1" means verified but non-blocking.

---

## Debugging Workflow

When a bug is reported on a specific browser:

1. **Reproduce.** Confirm the bug on the reported engine. Can you reproduce it on a different engine? If yes, it's not engine-specific — debug normally.
2. **Identify the divergence.** Is this a CSS feature gap? A JS API gap? An SVG rendering difference? A font difference? A layout/scroll behavior difference? Match to a section above.
3. **Check caniuse.** Does the feature have known engine gaps? What version introduced support? Is there a flag or prefix needed?
4. **Write a minimal repro.** Strip the page down to the minimal HTML/CSS/JS that reproduces the issue. This confirms the root cause.
5. **Apply the fixup from the relevant section above.** Prefer standards-compliant approaches. Fall back to engine-specific workarounds only when no standard fix exists.
6. **Re-test on at least one browser from each engine family.**

### Using caniuse.com

**Before shipping any feature that uses a CSS property, JS API, or HTML element introduced in the last 3 years**, check its engine support:

1. Navigate to `https://caniuse.com/?search=<feature-name>` (use the WebFetch tool).
2. Read the support table. Focus on these columns:
   - **Chrome** (Blink) — represents Chrome, Edge, Opera, Samsung Internet, Vivaldi, AOSP WebView
   - **Safari** (WebKit) — represents Safari macOS and all iOS browsers
   - **Firefox** (Gecko) — represents Firefox desktop and Android
3. Note the version where each engine gained support.
4. Compare against your project's target matrix. If any target engine lacks support:
   - Apply a fallback (CSS `@supports`, JS feature detection).
   - Document the gap in the compatibility report.
   - If the feature is progressive enhancement, ship it with the fallback as the baseline experience.
5. For features with partial or prefixed support (yellow/orange on caniuse), test explicitly on the affected engine.

**WebFetch pattern for quick lookups:**
```
WebFetch url="https://caniuse.com/?search=scrollbar-gutter"
```
Parse the resulting page for the support table. The "Current aligned" row shows the latest stable support status for each engine. Flag features as:
- **Safe:** Green across all target engines
- **Conditional:** Green on some, yellow on others — needs fallback
- **Blocked:** Red on any target engine — must polyfill or avoid

**When to check caniuse (non-exhaustive trigger list):**
- Using a CSS property you haven't used before in this project
- Using a CSS value function (`dvh`, `svh`, `lvh`, `min()`, `clamp()` already assumed safe)
- Using a CSS at-rule (`@container`, `@layer`, `@scope`, `@starting-style`)
- Using a JS API (`structuredClone`, `ResizeObserver`, `IntersectionObserver`, `View Transitions`)
- Using an HTML element (`<dialog>`, `<popover>`, `<search>`)
- Using a Web API (`scroll-driven animations`, `anchor positioning`, `view transitions`)
- Someone reports a bug on a specific browser

---

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "It works in Chrome, ship it" | Chrome is one engine. Safari users and Firefox users will see bugs. |
| "Safari is just buggy, nothing we can do" | WebKit has specific, documented behaviors. Fix them systematically. |
| "I'll check on real devices later" | Engine differences are deterministic. A VM/local Safari catches 90%. |
| "The user can pinch-zoom" | Not if you disabled it. And users shouldn't need to work around layout bugs. |
| "I added a UA sniff" | Feature detection is correct 99% of the time. UA sniffing is fragile and version-dependent. |
| "It's just a 1px difference" | 1px at 300dpi on a phone is visible. Cumulative small errors make a site look broken. |

---

## Output

After applying cross-browser fixes, present a summary:

```markdown
## Cross-Browser Uniformity Pass

Target matrix: Blink (Chrome 100+), WebKit (Safari 16+), Gecko (Firefox 120+)

### Fixes applied
- [Engine] [Section] — [One-line description of the fix]
- ...

### Remaining known gaps
- [Engine] [Section] — [What doesn't work and why (e.g., no engine support, waiting on spec)]
- ...

### Verification
- [ ] Checked on macOS Safari
- [ ] Checked on Chrome Windows/Linux
- [ ] Checked on Firefox
- [ ] Checked on iOS Safari (device or simulator)
- [ ] Checked on Android Chrome
```

## When NOT to Use

- **Backend-only changes** (APIs, database, server config) — no browser rendering surface
- **A11y-specific issues** — use `a11y-audit` skill instead. Browser engine differences in screen-reader behavior are a11y concerns, not rendering uniformity.
- **Performance issues reproducible across all engines** — use `performance-optimization` or `browser-testing-with-devtools`
- **Design feedback** — use the `impeccable` skill family for visual design, not engine uniformity
- **Runtime errors from app logic** (same stack trace across browsers) — use `debugging-and-error-recovery`

## Related Skills

Pair this skill with:

| Skill | When |
|---|---|
| `a11y-audit` | Verifying the fix doesn't break screen-reader or keyboard access |
| `browser-testing-with-devtools` | Visually verifying a fix in an actual browser (Chrome DevTools MCP) |
| `source-driven-development` | Looking up official spec text for a feature's intended behavior across engines |
| `frontend-ui-engineering` | Building components that need cross-engine consistency from the start |
| `performance-optimization` | Engine-specific performance differences (e.g., Core Web Vitals vary by engine) |
| Impeccable `adapt` | Responsive layout testing across device sizes (complement: this skill handles engine variance, adapt handles viewport variance) |
| Impeccable `overdrive` | When using cutting-edge APIs with partial engine support — overdrive includes per-API engine support notes |

