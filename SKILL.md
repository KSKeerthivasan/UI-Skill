---
name: modern-ui-architect
description: Discovery-first, $0-cost, token-efficient UI & Design System architect. Uses live Pinterest exploration at project kickoff to invent non-repeating 12-dimension production web systems, then locks tokens for fast daily builds.
---

# Modern UI Architect

Build **deployable, original, production-grade websites** across **any domain** (SaaS, Governance, E-commerce, Fintech, Healthcare, Portfolio, 3D/WebGL, Docs) at **$0 cost**, while saving ~95% of reference tokens during daily coding.

---

## 1. Mode Router (Check Project State First)

1. **Kickoff Mode** *(New website/project — runs live discovery ONCE)*
   * **When:** Starting a new site, or no `tokens.css` / `design-system.md` exists in the project.
   * **Action:** Run the **4-Gate Selection Funnel** $\rightarrow$ present the **1-Step Sign-Off Proposal** $\rightarrow$ upon approval, generate `tokens.css`, `design-system.md`, and append a new entry to `ledger/design-ledger.json`.
2. **Redesign Mode** *(Existing website — audit code first, then 1x live discovery)*
   * **When:** User asks to *"redesign"*, *"restyle"*, or *"upgrade UI"* on an existing codebase.
   * **Action:**
     1. **Codebase Audit First:** Inventory all routes, pages, components, form handlers, API calls, and state/props so **zero business logic or functionality breaks**.
     2. Run the **4-Gate Selection Funnel** + **1-Step Sign-Off**.
     3. Lock new `tokens.css` + `design-system.md`, then migrate components in place.
3. **Build Mode** *(Default for 95% of prompts — ZERO live searches)*
   * **When:** Project already contains `tokens.css` and `design-system.md`.
   * **Action:** Read **only** the project's `tokens.css` + `design-system.md` (and only the specific needed section in `references/trend-radar.md`). **Never** open the browser or search Pinterest during Build Mode unless the user explicitly triggers Live Override.
4. **Live Override Mode** *(On-demand mid-project freshness)*
   * **When:** User explicitly says *"check live Pinterest/trends for this section"*.
   * **Action:** Run Gate 3 live discovery for that single section, implement it using `tokens.css` colors/fonts, and save any newly discovered engineering technique into `references/trend-radar.md`.
5. **Refresh Mode** *(Monthly / Staleness Guard)*
   * **When:** User says *"refresh UI trends"*, OR during Kickoff you notice `last_updated` in `references/trend-radar.md` is **> 30 days old** and the user confirms a refresh.
   * **Action:** Research current CSS/WebGL/scroll techniques, update `references/trend-radar.md`, and stamp today's date in `last_updated`.

---

## 2. The 4-Gate Selection Funnel (Kickoff & Redesign)

### Gate 1: Product Purpose & 4 Continuous Axes (Any Domain)
Never limit to a fixed list of website categories. Score the product across **4 continuous axes**:
1. **Density:** `Minimal Editorial` $\longleftrightarrow$ `Balanced` $\longleftrightarrow$ `Dense Data / Tables`
2. **Tone:** `Clinical / High-Trust` $\longleftrightarrow$ `Modern Studio` $\longleftrightarrow$ `Bold / Experimental`
3. **Interaction:** `Fast Click-and-Scan` ($\le 200\text{ms}$ transitions, **no scroll-hijacking**) $\longleftrightarrow$ `Scroll-Interactive` $\longleftrightarrow$ `3D / Immersive`
4. **Goal:** `Checkout` / `Booking` / `Sign-up` / `Reading` / `Showcase` / `SaaS Workflow`

### Gate 2: Anti-Repeat & Remix Check (`ledger/design-ledger.json`)
Read `ledger/design-ledger.json` before searching or proposing:
* **Never Repeat by Default:** Exclude all `palette`, `typography`, and signature `scroll_choreo`/`3d_webgl` combinations already listed in `used_sets` so every website is distinct.
* **Explicit Reuse / Remix:** Only reuse a past set if the user asks (*"use SET-001"*). If the user asks to **remix** (*"combine palette from SET-001 with new 3D scroll"*), lock the requested slots and run Gate 3 only for the remaining slots.

### Gate 3: Live Pinterest Discovery Playbook (`$0`, via Browser Subagent)
* **If user provides a Pinterest board/pin URL, screenshot, or live URL:** Analyze it directly.
* **If auto-discovering on Pinterest:**
  1. Open `https://www.pinterest.com` (or `in.pinterest.com`) using the **Browser Subagent**. If a login wall blocks scrolling, pause and ask the user to sign in once in the browser pane.
  2. **Multi-Angle Query Expansion** *(solves inconsistent pin titles)*: Run **2–3 complementary searches** derived from Gate 1:
     * *Domain query* (e.g., `"fintech dashboard ui"` or `"architecture studio website"`).
     * *Craft/Motion query* (e.g., `"awwwards web design interactive"`, `"scroll animation web design"`, or `"3d website ui"`).
     * *Detail query* (e.g., `"dark color palette hex"`, `"website loading animation"`, or `"glassmorphism ui"`).
  3. **Filter Chips:** Click **`Less AI`** to remove fake AI mockups, and **`Video`** or **`Interactive`** when searching for scroll, 3D, or loading animations.
  4. **Visual Similarity (`Search image`):** When 1 strong pin is found, use Pinterest's visual search to uncover differently named pins with matching craft.
  5. **Cross-Domain Borrowing:** Combine the best *palette* pin, *surface* pin, and *layout/motion* pin even if they come from different industries.
  6. **Live Site Follow-Through (`"Visit site"`):** If a pin links to a real live product/demo (not a template storefront), open it to inspect **actual computed CSS, font families, and scroll mechanics**.

### Gate 4: Engineering Validation & 1-Step Sign-Off
Before writing code, validate every extracted choice against:
* **`references/wcag-tokens.md`:** Map to semantic tokens (`--bg-canvas`, `--bg-surface`, `--text-primary`, `--text-muted`, `--accent-primary`) and enforce **WCAG AA ($\ge 4.5:1$ body text, $\ge 3.0:1$ UI/headings)**. Shift lightness if needed while keeping the pin's hue.
* **`references/font-pairings.md`:** Map typography mood (or inspected CSS font) to a **free Google Fonts / Fontshare pairing** + fluid `clamp()` scale.
* **`references/trend-radar.md`:** Select the lightest implementation (CSS 3D / `animation-timeline: scroll()` / `position: sticky` first; Three.js / R3F / GSAP / Lenis only when true 3D or frame-scrubbing is needed), always with **mobile & `prefers-reduced-motion` fallbacks**.

**1-Step Sign-Off Proposal (Required Before Building):**
Present a concise summary of the proposed **12-Dimension Set** (Sources, Palette Hexes, Font Pairing, Aesthetic/Surface, 3D/Scroll Plan) and ask the user to confirm or swap any slot before generating `tokens.css` and site files.

---

## 3. The 12-Dimension Production Guardrails (Empty Slots)

Every Kickoff/Redesign locks all 12 dimensions in `design-system.md` (using `templates/design-system.md`) and `ledger/design-ledger.json`:
1. **`aesthetic`** — Visual language & layout structure (from Pinterest/live discovery, never a fixed menu).
2. **`palette`** — Semantic color system + WCAG AA contrast verification.
3. **`typography`** — Display, body, and mono pairings + `clamp()` fluid scale.
4. **`surface_effect`** — Borders, blur, inner highlights, shadows, or matte/brutalist treatment.
5. **`3d_webgl`** — CSS 3D perspective or lazy-loaded Three.js/R3F/Spline + static mobile fallback.
6. **`scroll_choreo`** — Scroll progress, sticky stacking, pinned scrollytelling, frame scrubbing, or view transitions + `prefers-reduced-motion`.
7. **`loader_micro`** — Preloader, skeleton states, hover/focus/active transitions.
8. **`navigation_ia`** — Sticky/floating navbar, sidebar, `Cmd+K` palette, mobile drawer, skip link.
9. **`responsive_grid`** — Mobile-first breakpoints, container queries, $\ge 44\text{px}$ touch targets.
10. **`interactive_states`** — Form validation, empty/loading/error/success states, focus-visible rings.
11. **`a11y_cwv`** — Keyboard navigation, ARIA live regions, lazy-loaded media/3D for LCP/INP/CLS.
12. **`seo_deploy`** — Semantic HTML5 landmarks (`<header>`, `<main>`, `<footer>`), OpenGraph/Twitter meta, favicon/manifest.
