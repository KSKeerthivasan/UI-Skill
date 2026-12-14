---
name: modern-ui-architect
description: Discovery-first, $0-cost, token-efficient UI & Design System architect. Uses live Pinterest exploration at project kickoff to invent non-repeating 12-dimension production web systems, then locks tokens for fast daily builds.
---

# Modern UI Architect

Build **deployable, original, production-grade websites** (any domain: SaaS, Governance, E-commerce, Fintech, Portfolio, 3D/WebGL, Docs) at **$0 cost** while saving ~95% of reference tokens during daily coding.

---

## Modes (Route First)

1. **Kickoff Mode** *(New website/project — runs live discovery 1x)*
   * Trigger: *"new site"*, *"kickoff"*, *"design system"*, or no `tokens.css` / `design-system.md` exists in the project.
   * Action: Run the **4-Gate Selection Funnel** below $\rightarrow$ get **1-Step User Sign-Off** $\rightarrow$ write `tokens.css` + `design-system.md` + append to `ledger/design-ledger.json`.
2. **Redesign Mode** *(Existing website — audit first, then 1x live discovery)*
   * Trigger: *"redesign"*, *"restyle"*, *"upgrade UI"* on an existing codebase.
   * Action: **Audit existing routes, components, forms, and data props first** so nothing breaks $\rightarrow$ run Kickoff Funnel $\rightarrow$ migrate components in place using `tokens.css`.
3. **Build Mode** *(Default for 95% of prompts — ZERO live searches)*
   * Trigger: Project already has `tokens.css` / `design-system.md`.
   * Action: Read **only** the project's `tokens.css` + `design-system.md` (and only the needed recipe in `references/trend-radar.md`). **Never** open the browser or search Pinterest in Build Mode unless explicitly asked.
4. **Live Override Mode** *(On-demand mid-project freshness)*
   * Trigger: User explicitly asks *"check live Pinterest/trends for this section"*.
   * Action: Run live discovery for that section and save any new engineering pattern into `references/trend-radar.md`.
5. **Refresh Mode** *(Monthly / when `references/trend-radar.md` `last_updated` > 30 days)*
   * Trigger: User asks *"refresh UI trends"* (or accepts a staleness prompt).
   * Action: Update `references/trend-radar.md` with current CSS/WebGL/scroll engineering recipes and update `last_updated`.

---

## The 4-Gate Selection Funnel (Kickoff & Redesign)

### Gate 1: Product Purpose & 4 Continuous Axes (Any Domain)
Never restrict to a closed list of categories. Evaluate the target product across 4 axes:
1. **Density:** Minimal Editorial $\longleftrightarrow$ Dense Data/Tables
2. **Tone:** Clinical/High-Trust $\longleftrightarrow$ Bold/Experimental
3. **Interaction:** Fast Click-and-Scan ($\le 200\text{ms}$, **no scroll-hijacking**) $\longleftrightarrow$ Immersive Scroll/3D
4. **Goal:** Checkout / Booking / Sign-up / Reading / Showcase

### Gate 2: Anti-Repeat Check (`ledger/design-ledger.json`)
Read `ledger/design-ledger.json`. **Exclude** previously used palettes, font pairings, and signature scroll combos so every website is original—unless the user explicitly requests *"reuse Set #X"* or *"remix [slot] from Set #X + [slot] from Set #Y"*.

### Gate 3: Live Pinterest Discovery (Multi-Angle, `$0`)
* **With user board/pin/screenshot/URL:** Extract directly from the provided reference.
* **Auto-Discovery (via Browser Subagent):** Never rely on 1 literal keyword. Run **2–3 query angles** (Domain + Craft/Vibe with **`Less AI`** and **`Video`/`Interactive`** chips + Detail/Effect), use Pinterest **`Search image`** for visual similarity, allow **cross-domain borrowing** (e.g., palette from nature pin + glass from UI pin), and follow `"Visit site"` links when a real live demo exists to inspect computed CSS/fonts.

### Gate 4: Deployability Filter & 1-Step Sign-Off
Validate against `references/wcag-tokens.md` ($\ge 4.5:1$ contrast), `references/font-pairings.md` (free Google Fonts / Fontshare + `clamp()`), and `references/trend-radar.md` (lightest CSS/WebGL/scroll tech + mobile & `prefers-reduced-motion` fallbacks).
Present the proposed **12-Dimension Set** concisely for **1-step user approval** before generating `tokens.css` and code.

---

## 12-Dimension Production Guardrails (Empty Slots, Never a Static Menu)
Every Kickoff/Redesign locks all 12 slots in `design-system.md` & `ledger/design-ledger.json`:
1. `aesthetic` | 2. `palette` | 3. `typography` | 4. `surface_effect` | 5. `3d_webgl` | 6. `scroll_choreo` | 7. `loader_micro` | 8. `navigation_ia` | 9. `responsive_grid` | 10. `interactive_states` | 11. `a11y_cwv` | 12. `seo_deploy`
