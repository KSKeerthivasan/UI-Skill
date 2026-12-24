---
name: modern-ui-architect
description: Discovery-first, $0-cost, token-efficient UI & Enterprise UX architect. Uses live Pinterest exploration at kickoff, enforces WCAG 2.2 / WAI-ARIA UX standards, locks 12-dimension tokens for fast builds, and verifies before publishing reproducible blueprints to GitHub.
---

# Modern UI Architect

Build **deployable, original, enterprise-grade websites** across **any domain** (SaaS, Governance, E-commerce, Fintech, Healthcare, Portfolio, 3D/WebGL, Docs) at **$0 cost**, saving ~95% of reference tokens during daily coding.

---

## 1. Mode Router (Check Project State First)

1. **Kickoff Mode** *(New website/project — runs live discovery ONCE)*
   * **When:** Starting a new site, or no `tokens.css` / `design-system.md` exists in the project.
   * **Action:** Save WIP pin explorations in `ledger/drafts/<slug>.md` (git-ignored) $\rightarrow$ run **4-Gate Selection Funnel** $\rightarrow$ get **1-Step User Sign-Off** $\rightarrow$ generate `tokens.css`, `design-system.md`, and log `SET-XXX` in `ledger/design-ledger.json`.
2. **Redesign Mode** *(Existing website — audit code & components first, then 1x live discovery)*
   * **When:** User asks to *"redesign"*, *"restyle"*, or *"upgrade UI"* on an existing codebase.
   * **Action:**
     1. **Codebase & Component Audit First:** Inventory all routes, pages, **tables, KPI cards, tabs, filters, drawers, charts, steppers, forms**, API calls, and state/props so **zero business logic breaks**.
     2. Run the **4-Gate Selection Funnel** (explicitly searching Pinterest for matching component patterns present in the app) + **1-Step Sign-Off**.
     3. Lock new `tokens.css` + `design-system.md`, then migrate components in place enforcing `references/ux-standards.md`.
3. **Build Mode** *(Default for 95% of prompts — ZERO live searches)*
   * **When:** Project already has `tokens.css` and `design-system.md`.
   * **Action:** Read **only** the project's `tokens.css` + `design-system.md` (and only needed sections of `references/ux-standards.md` or `references/trend-radar.md`). **Never** open the browser or search Pinterest during Build Mode unless explicitly asked.
4. **Live Override Mode** *(On-demand mid-project freshness)*
   * **When:** User explicitly says *"check live Pinterest/trends for this section"*.
   * **Action:** Run Gate 3 live discovery for that single section, implement using `tokens.css`, log candidate pins in `ledger/drafts/<slug>.md`, and save any newly discovered reusable technique to `references/trend-radar.md` or `references/ux-standards.md`.
5. **Refresh Mode** *(Monthly / Staleness Guard)*
   * **When:** User says *"refresh UI trends"*, OR during Kickoff `last_updated` in `references/trend-radar.md` is **> 30 days old** and the user confirms.
   * **Action:** Update `references/trend-radar.md` with current CSS/WebGL/scroll techniques and stamp today's date in `last_updated`.
6. **Finalize & Publish Mode** *(Post-build verification + GitHub blueprint sync)*
   * **When:** Website build or redesign is complete and user says *"finalize UI blueprint"* / *"publish to UI-Skill"* / *"save as favorite"* (prompt the user once after completing a build).
   * **Mandatory 4-Step Verification Gate (NEVER push blindly):**
     1. **Verify Against Website Code & Live UI:** Inspect the actual implemented files (`tokens.css`, Tailwind config, components, routes) and/or live rendered site to confirm exact colors, fonts, components, and behaviors that shipped.
     2. **Pin-to-Implementation Diff Check:** Compare candidate pins in `ledger/drafts/<slug>.md` (or project `DESIGN_AND_TOOLS.md`) against the verified website. Keep **only** shipped/matched pins; exclude or explicitly flag rejected/evaluated-only pins as *Evaluated Only — Not Shipped*.
     3. **User Confirmation Gate:** Present the verified **Pin-to-Website Match Summary** (plus optional `status`: `"favorite"`/`"approved"` and `feedback`) and wait for approval.
     4. **Write Blueprint, Promote Reusable Rules & Push:** Write `ledger/blueprints/SET-XXX-<slug>.md` using `ledger/blueprints/BLUEPRINT-TEMPLATE.md` (with dynamic Element-by-Element table), update `ledger/design-ledger.json`, promote any brand-new reusable UX/engineering rule into `references/ux-standards.md` or `references/trend-radar.md` (keep `SKILL.md` lean), remove the draft file, commit, and push to GitHub.

---

## 2. The 4-Gate Selection Funnel (Kickoff & Redesign)

### Gate 1: Product Purpose & 4 Continuous Axes (Any Domain)
Evaluate *any* website across **4 continuous axes** (never a closed category list):
1. **Density:** `Minimal Editorial` $\longleftrightarrow$ `Balanced` $\longleftrightarrow$ `Dense Data / Tables`
2. **Tone:** `Clinical / High-Trust` $\longleftrightarrow$ `Modern Studio` $\longleftrightarrow$ `Bold / Experimental`
3. **Interaction:** `Fast Click-and-Scan` ($\le 200\text{ms}$, **no scroll-hijacking**) $\longleftrightarrow$ `Scroll-Interactive` $\longleftrightarrow$ `3D / Immersive`
4. **Goal:** `Checkout` / `Booking` / `Sign-up` / `Reading` / `Showcase` / `SaaS Workflow`

### Gate 2: Anti-Repeat & Remix Check (`ledger/design-ledger.json`)
Read `ledger/design-ledger.json` before searching or proposing:
* **Never Repeat by Default:** Exclude `palette`, `typography`, and signature `scroll_choreo`/`3d_webgl` combos already in `used_sets`.
* **Explicit Reuse / Remix:** Reuse a past set only if requested (*"use SET-002"*). Support cross-set remixing (*"combine palette from SET-001 with table/drawer UX from SET-002"*), prioritizing sets marked `"favorite"`.

### Gate 3: Live Pinterest Discovery Playbook (`$0`, via Browser Subagent)
* **With user board/pin URL, screenshot, or live URL:** Analyze directly.
* **Auto-Discovery:**
  1. Open Pinterest via **Browser Subagent** (pause for 1-time login if blocked).
  2. **Multi-Angle Query Expansion:** Run **2–3 complementary searches** from Gate 1: *Domain* (`"fintech dashboard ui"`), *Craft/Motion* (`"awwwards web design interactive"`, `"3d website ui"`), and *Component/Detail* (matching elements needed: `"data table filter ui"`, `"kpi cards ui"`, `"left sidebar drawer ui"`, `"dark color palette hex"`, `"website loading animation"`).
  3. **Filter Chips:** Use **`Less AI`** to strip fake AI mockups, and **`Video` / `Interactive`** for scroll, 3D, or loaders.
  4. **Visual Similarity (`Search image`) & Cross-Domain Borrowing:** Follow visual similarity to find differently named high-craft pins and combine best palette + surface + component pins across domains.
  5. **Live Site Follow-Through (`"Visit site"`):** Open real live product demos (skipping template storefronts) to inspect computed CSS, fonts, and motion.

### Gate 4: Engineering, UX & Deployability Filter + 1-Step Sign-Off
Validate against:
* **`references/ux-standards.md`:** Native `<dialog>` / Popover API / Anchor Positioning / `@starting-style`, Roving Tabindex (`Arrow` keys inside widgets, `Tab` between regions), layered `Esc` + focus restoration, WCAG 2.2 Focus Not Obscured, Logo $\rightarrow$ Home (`/`), collapsible drawer, URL-synced filters, `tabular-nums`, loading/empty/error states.
* **`references/wcag-tokens.md`:** 3-tier tokens + OKLCH perceptual uniformity + WCAG AA ($\ge 4.5:1$ body, $\ge 3.0:1$ UI/headings).
* **`references/font-pairings.md`** & **`references/trend-radar.md`:** Free Google Fonts/Fontshare + `clamp()`, lightest CSS/WebGL/scroll tech + mobile & `prefers-reduced-motion` fallbacks.

Present the proposed **12-Dimension Set** concisely for **1-step user approval** before generating `tokens.css` and code.

---

## 3. The 12-Dimension Production Guardrails (Empty Slots)

Every Kickoff/Redesign locks all 12 slots in `design-system.md` & `ledger/design-ledger.json`:
1. `aesthetic` | 2. `palette` | 3. `typography` | 4. `surface_effect` | 5. `3d_webgl` | 6. `scroll_choreo` | 7. `loader_micro` | 8. `navigation_ia` | 9. `responsive_grid` | 10. `interactive_states` | 11. `a11y_cwv` | 12. `seo_deploy`
