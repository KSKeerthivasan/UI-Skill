# Semantic Color Tokens & WCAG Guardrails (`wcag-tokens.md`)

> **Rule:** Never copy raw hex codes blindly from a Pinterest image into text/background pairs without verifying readability.

---

## 1. Required Semantic Roles
Every `tokens.css` must map raw palette colors into these semantic roles:
* `--bg-canvas`: Primary page background
* `--bg-surface`: Card / panel / navbar background
* `--bg-surface-elevated`: Modal / hover / active card surface
* `--text-primary`: Main headings and body copy
* `--text-muted`: Secondary labels, captions, metadata
* `--accent-primary`: Primary CTA, active states, focus rings
* `--border-subtle`: Hairline dividers (`1px`)
* `--status-success` / `--status-warning` / `--status-error`: Form & system feedback

## 2. WCAG AA Contrast Gate
* **Body text (`--text-primary` on `--bg-canvas` / `--bg-surface`):** Minimum **4.5:1** contrast ratio.
* **Large headings / UI components / focus rings:** Minimum **3.0:1** contrast ratio.
* **If a Pinterest palette fails contrast:** Keep the pin's hue/saturation identity, and shift lightness (`L` in HSL/OKLCH) on `--bg-canvas` or `--text-primary` until it passes.

## 3. Interactive & Accessibility Baseline
* Minimum **44x44px** touch target on buttons and nav links.
* Visible `:focus-visible` outline (`2px solid var(--accent-primary)`).
* Skip-to-content link (`<a class="skip-link" href="#main">`) on all public pages.
* Never rely on color alone for form errors (pair with text + `aria-live="polite"`).
