# Modern UI Architect (`modern-ui-architect`)

> A `$0`-cost, discovery-first UI and Enterprise UX skill for AI coding agents that pulls live Pinterest inspiration once per project, locks a non-repeating 12-dimension design system, and verifies shipped code before publishing blueprints to GitHub.

[![Cost](https://img.shields.io/badge/Cost-%240%20No%20Paid%20APIs-1C1C1F?style=flat-square&labelColor=09090B)](SKILL.md)
[![Token Savings](https://img.shields.io/badge/Build%20Tokens-~95%25%20Saved-1C1C1F?style=flat-square&labelColor=09090B)](#token-budget)
[![Standards](https://img.shields.io/badge/UX-WCAG%202.2%20%2F%20OKLCH-1C1C1F?style=flat-square&labelColor=09090B)](references/ux-standards.md)
[![License](https://img.shields.io/badge/License-MIT-1C1C1F?style=flat-square&labelColor=09090B)](LICENSE)

[Why](#why-modern-ui-architect) · [Architecture](#architecture) · [Scenarios](#scenarios--walkthroughs) · [Modes](#6-execution-modes) · [12D Guardrails](#12-dimension-guardrails) · [Blueprints](#reproducible-blueprints) · [Quickstart](#quickstart) · [Limitations](#honest-limitations) · [Contributing](#contributing)

---

## Why Modern UI Architect?

* **Stops generic AI templates:** Instead of picking from a fixed dropdown of styles, `modern-ui-architect` searches live Pinterest boards (`Less AI` + `Video` chips, visual similarity, and `"Visit site"` live CSS inspection) at project kickoff.
* **Cuts token burn by ~95%:** Live browser discovery runs **once per project**. Daily coding (`Build Mode`) reads only the locked `tokens.css` and `design-system.md` (~400–900 tokens per prompt).
* **Enforces enterprise UX, not just colors:** Ships native `<dialog>` / Popover API / Anchor Positioning, `Esc` layered dismiss with focus restoration, Roving Tabindex (`Arrow` keys inside widgets), Logo $\rightarrow$ Home (`/`), URL-synced filters, `tabular-nums`, and loading/empty/error states ([ux-standards.md](references/ux-standards.md)).
* **Never repeats a design system:** [design-ledger.json](ledger/design-ledger.json) records every shipped system (`SET-XXX`) and excludes past palettes, fonts, and scroll signatures on new projects—while supporting cross-set remixing.
* **No blind GitHub pushes:** Exploratory pins stay in git-ignored `ledger/drafts/`. Only code-verified, user-approved designs become reproducible blueprints in `ledger/blueprints/`.

---

## Architecture

![Modern UI Architect 4-Gate Funnel and Verification Pipeline](docs/assets/architecture.svg)

---

## Scenarios & Walkthroughs

### Scenario 1 — Building a Brand-New Portfolio or 3D Showcase
1. **Prompt 1 (`Kickoff Mode`):** *"Use `modern-ui-architect` to kickoff a creative developer portfolio."*
2. The agent checks `design-ledger.json` (excluding past sets), searches Pinterest once with `Less AI` + `Video` chips, and presents a **12D Proposal** (e.g., 3D stage, kinetic typography, Ocean Steward palette, preloader) for 1-step approval.
3. Once approved, it locks `tokens.css` + `design-system.md`. **Prompts 2, 3, 4…** (`Build Mode`) read only those lock files—zero extra searches.

### Scenario 2 — Redesigning an Existing Website (Tables, Cards, Tabs, Filters, Drawers)
1. **Prompt 1 (`Redesign Mode`):** *"Redesign this existing SaaS dashboard using `modern-ui-architect`."*
2. The agent audits existing routes, tables, KPI cards, tabs, filter bars, and forms **first** so no logic breaks—then searches Pinterest for matching component patterns (e.g., hairline data tables, slide-over drawers, dark-terminal charts).
3. Enforces [ux-standards.md](references/ux-standards.md) (`Esc` layered dismiss, `Arrow` key navigation, `tabular-nums`, URL-synced filters) while migrating components in place.

### Scenario 3 — Saving & Publishing a Completed Website (`Mode 6`)
1. When your website is finished, the agent prompts you (or you run `/modern-ui-architect finalize UI blueprint`).
2. It **inspects the shipped code**, diffs draft pins in `ledger/drafts/` against what actually shipped (dropping unused experiments), and asks for your confirmation.
3. Once confirmed, it saves `ledger/blueprints/SET-XXX-<slug>.md`, updates `design-ledger.json` (including `"favorite"` status & feedback), and pushes to GitHub.

### Scenario 4 — Remixing Elements Across Past Websites
* *"Combine the `palette` from `SET-001` with the `left-nav-rail-cmdk` and `right-slide-over-inspector-drawer` from `SET-002`."*
* The agent locks those exact proven components and only searches Pinterest for any remaining slots.

### Token Budget

| Workflow Mode | When It Runs | Est. Reference Overhead |
| :--- | :--- | :--- |
| **Pure Live-First (Avoided)** | Every UI prompt | ~15,000 – 35,000+ tokens/prompt |
| **`Kickoff` / `Redesign`** | 1x per new site or redesign | ~3,000 – 6,000 tokens (1x) |
| **`Build` (Default)** | Daily pages, components, edits (95% of prompts) | **~400 – 900 tokens/prompt (~95% savings)** |
| **`Refresh`** | Monthly or when `last_updated` > 30 days | ~5,000 – 8,000 tokens (1x) |

---

## 6 Execution Modes

| Mode | Trigger | Behavior |
| :--- | :--- | :--- |
| **1. `Kickoff`** | New project (no `tokens.css`) | Writes WIP pins to `ledger/drafts/` $\rightarrow$ 4-Gate Funnel $\rightarrow$ 1-Step Sign-Off $\rightarrow$ locks `tokens.css` & `design-system.md` |
| **2. `Redesign`** | Existing codebase | Audits routes, tables, cards, tabs, filters, drawers, and state/props **first** $\rightarrow$ component-aware Kickoff $\rightarrow$ in-place migration |
| **3. `Build`** | `tokens.css` exists | Reads only `tokens.css` + `design-system.md`; **zero** browser calls or live searches |
| **4. `Live Override`** | *"check live Pinterest for..."* | Runs 1-off live discovery for a single section; promotes reusable patterns to `references/` |
| **5. `Refresh`** | *"refresh UI trends"* / >30d stale | Updates [trend-radar.md](references/trend-radar.md) and stamps `last_updated` |
| **6. `Finalize & Publish`** | *"finalize UI blueprint"* | Diffs draft pins against shipped code $\rightarrow$ user confirmation $\rightarrow$ writes `ledger/blueprints/SET-XXX.md` $\rightarrow$ commits & pushes |

---

## 12-Dimension Guardrails

The 12 dimensions are **empty production slots** filled fresh from discovery (never a closed menu of styles):

| # | Slot | What Gets Locked |
| :---: | :--- | :--- |
| 1 | `aesthetic` | Visual language & layout structure from Pinterest/live discovery |
| 2 | `palette` | 3-tier tokens (`Primitive -> Semantic -> Component`), OKLCH + WCAG AA ([wcag-tokens.md](references/wcag-tokens.md)) |
| 3 | `typography` | Free Google Fonts / Fontshare pairings + `clamp()` fluid scale ([font-pairings.md](references/font-pairings.md)) |
| 4 | `surface_effect` | Glassmorphism, blur, inner highlights, hairline borders, or matte depth |
| 5 | `3d_webgl` | CSS 3D perspective or lazy-loaded Three.js/R3F/Spline + static mobile fallback |
| 6 | `scroll_choreo` | Scroll progress, sticky stacking, pinned scrollytelling, frame scrubbing + `prefers-reduced-motion` |
| 7 | `loader_micro` | Preloaders (<800ms), skeletons, hover/focus transitions |
| 8 | `navigation_ia` | Logo $\rightarrow$ Home (`/`), collapsible drawer, `Cmd/Ctrl + K`, URL-synced tabs/filters, skip link |
| 9 | `responsive_grid` | Mobile-first breakpoints, container queries, ≥ 44px touch targets |
| 10 | `interactive_states` | Inline form validation, loading/empty/error states, focus-visible rings, Roving Tabindex |
| 11 | `a11y_cwv` | Layered `Esc` + focus restoration, WCAG 2.2 Focus Not Obscured, lazy media for LCP/INP/CLS |
| 12 | `seo_deploy` | Semantic HTML5 landmarks, OpenGraph/Twitter meta, favicon/manifest |

---

## Reproducible Blueprints

Shipped designs live in [ledger/blueprints/](ledger/blueprints/) and are indexed in [ledger/design-ledger.json](ledger/design-ledger.json):

* **`SET-001` — Spatial Agent Studio (Demo):** 3D CSS perspective stage + Ocean Steward glassmorphism + Ring/Dots preloader.
* **[`SET-002` — Sentinel Fraud Detection Terminal](ledger/blueprints/SET-002-sentinel-fraud-detection.md):** Clinical obsidian (`#09090B` / `#111113`) ML analytics terminal built from 16 shipped Pinterest pins across left rail/`Cmd+K`, slide-over inspector drawer, hairline tabular tables, and dark-terminal Recharts/SHAP visuals.

Any future prompt can reuse or remix individual elements across sets (e.g., *"Use `palette` from `SET-001` with the `right-slide-over-inspector-drawer` from `SET-002`"*).

---

## Quickstart

### Install (Windows PowerShell — Antigravity / Antigravity IDE)
```powershell
git clone https://github.com/KSKeerthivasan/UI-Skill.git "$env:USERPROFILE\.agents\skills\modern-ui-architect"
```

### Install (macOS / Linux — Antigravity / Cursor / Claude Code)
```bash
git clone https://github.com/KSKeerthivasan/UI-Skill.git ~/.agents/skills/modern-ui-architect
```

### Run Your First Prompt
```text
/modern-ui-architect kickoff a design system using Pinterest once for an AI observability SaaS
```

**Expected Result:**
1. The agent scores your product on the 4 axes, checks `design-ledger.json`, searches Pinterest (`$0` via browser), and presents a **12-Dimension Proposal** for 1-step approval.
2. Once approved, it writes `tokens.css` and `design-system.md` so all follow-up prompts build consistently without re-searching.

---

## Honest Limitations

* **Pinterest exposes pixels, not source code:** Pins show images and short videos; HEX values and layout mechanics must be read visually or via `"Visit site"` live DOM inspection.
* **Login wall on unauthenticated browsing:** Pinterest prompts for sign-up after ~15–25 pins unless you use a free account or paste a public board/screenshot.
* **Build Mode intentionally skips live search:** New sections needing fresh visual inspiration require an explicit `Live Override` prompt.

---

## Repository Structure

```text
UI-Skill/
├── SKILL.md                                    # Core router, 6 modes, 4-Gate Funnel, 12D guardrails
├── README.md                                   # Project documentation
├── LICENSE                                     # MIT License
├── docs/
│   └── assets/
│       └── architecture.svg                    # Dark-obsidian 4-Gate + Verification diagram
├── ledger/
│   ├── design-ledger.json                      # Anti-repeat index, status/feedback, component highlights
│   ├── drafts/                                 # Git-ignored WIP pin explorations
│   └── blueprints/                             # Code-verified, reproducible website blueprints
│       ├── BLUEPRINT-TEMPLATE.md               # Dynamic Element-by-Element blueprint schema
│       └── SET-002-sentinel-fraud-detection.md # Sentinel ML terminal blueprint
├── references/
│   ├── ux-standards.md                         # Enterprise UX, WCAG 2.2, Native CSS APIs, Tables/KPIs/Drawers
│   ├── wcag-tokens.md                          # 3-tier tokens, OKLCH color system, WCAG AA contrast
│   ├── trend-radar.md                          # Scroll, 3D, Bento, Data Viz, D2/Shields/Pillow tooling
│   └── font-pairings.md                        # Free Google Fonts / Fontshare pairings + clamp() scales
└── templates/
    ├── tokens.css                              # Starter CSS variables + Tailwind v4 @theme bridge
    └── design-system.md                        # Starter 12D project design-lock template
```

---

## Contributing

Pull requests are welcome for `references/ux-standards.md`, `references/trend-radar.md`, `references/font-pairings.md`, and `references/wcag-tokens.md`. See [LICENSE](LICENSE) (MIT).
