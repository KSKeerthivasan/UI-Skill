# Modern UI Architect (`modern-ui-architect`)

> A `$0`-cost, discovery-first UI & Design System skill for AI coding agents that pulls live Pinterest inspiration once per project, locks a non-repeating 12-dimension design system, and cuts daily UI token burn by ~95%.

[![License: MIT](https://img.shields.io/badge/License-MIT-teal.svg)](#license)
[![Cost: $0](https://img.shields.io/badge/Cost-%240%20No%20Paid%20APIs-brightgreen.svg)](#why-modern-ui-architect)
[![Agents: Antigravity | Cursor | Claude Code](https://img.shields.io/badge/Agents-Antigravity%20%7C%20Cursor%20%7C%20Claude%20Code-blue.svg)](#installation)

---

## Why Modern UI Architect?

* **Fixes Stale AI Taste:** Static UI prompts produce dated, look-alike templates. `modern-ui-architect` explores live Pinterest boards and searches (`Less AI` + `Video` chips, visual similarity, and `"Visit site"` live CSS inspection) at project kickoff.
* **Stops Token Burn:** Pure live-browsing on every prompt burns ~15,000–35,000+ tokens. This skill searches live **1x per project**, then runs daily coding (`Build Mode`) from a ~400–900 token lock file.
* **Eliminates "Same-UI Syndrome":** `ledger/design-ledger.json` records every used system and blocks repeating palettes, font pairings, or scroll combos across projects—while letting you remix individual slots on command.
* **Ships Deployable Public Websites:** Enforces 12 production guardrails (WCAG AA contrast, free Google Fonts/Fontshare, 3D/mobile fallbacks, `prefers-reduced-motion`, form states, Core Web Vitals, and SEO) across *any* domain.

---

## Features

* **4-Axis Domain Evaluation:** Works for any product (B2B/Governance SaaS, E-commerce, Fintech, 3D Showcases, Portfolios, Docs) by scoring *Density, Tone, Interaction,* and *Goal* instead of a closed category list.
* **4-Gate Selection Funnel:** Routes Purpose $\rightarrow$ Anti-Repeat Ledger $\rightarrow$ Multi-Angle Pinterest Discovery $\rightarrow$ Engineering/WCAG Validation + 1-Step User Sign-Off.
* **5 Execution Modes:** `Kickoff`, `Redesign` (audits existing routes/logic first), `Build` (zero live search), `Live Override`, and `Refresh`.
* **Modular 12-Dimension Remixing:** Combine `palette` from one past set with `surface_effect` or `3d_webgl` from another to invent new systems without starting from zero.

---

## Quickstart

Clone the skill into your agent's skills directory (PowerShell on Windows):

```powershell
git clone https://github.com/KSKeerthivasan/UI-Skill.git "$env:USERPROFILE\.agents\skills\modern-ui-architect"
```

Then prompt your agent:

```text
Use modern-ui-architect to kickoff a design system for an AI observability SaaS.
```

**Expected Result:**
1. The agent scores your product on the 4 axes, checks `ledger/design-ledger.json`, runs multi-angle Pinterest discovery (`$0` via browser), and presents a **12-Dimension Proposal** (palette hexes, font pairing, aesthetic, 3D/scroll plan) for your 1-step approval.
2. Once approved, it writes `tokens.css` and `design-system.md` in your project and logs `SET-XXX` in `ledger/design-ledger.json` so subsequent prompts build consistently at ~95% lower token cost.

---

## Usage

* **From Your Own Pinterest Board:**
  ```text
  Use modern-ui-architect with this Pinterest board <URL> to design a creative developer portfolio.
  ```
* **Redesign an Existing Website Safely:**
  ```text
  Audit and redesign this existing website using modern-ui-architect without breaking routes or forms.
  ```
* **Remix Saved Sets:**
  ```text
  Combine palette from SET-001 with a new 3D scroll choreography from Pinterest.
  ```
* **Mid-Project Live Section Lookup:**
  ```text
  Check live Pinterest trends for this hero section.
  ```
* **Refresh Engineering Cheat Sheet:**
  ```text
  Refresh UI trends in modern-ui-architect.
  ```

---

## Architecture & Token Efficiency

```mermaid
flowchart LR
    A["Gate 1: 4 Continuous Axes\n(Density, Tone, Interaction, Goal)"] --> B["Gate 2: Anti-Repeat Ledger\n(Exclude used sets in design-ledger.json)"]
    B --> C["Gate 3: Live Pinterest Discovery\n(Multi-angle + Less AI + Video + Visit site)"]
    C --> D["Gate 4: Deployability Filter\n(WCAG AA + Free Fonts + 3D/Scroll Perf)"]
    D --> E["1-Step User Sign-Off\n(Lock tokens.css + design-system.md)"]
```

| Workflow Mode | When It Runs | Est. Reference Token Overhead |
| :--- | :--- | :--- |
| **Pure Live-First (Avoided)** | Every UI prompt | ~15,000 – 35,000+ tokens/prompt |
| **Kickoff / Redesign Mode** | 1x per new website or redesign | ~3,000 – 6,000 tokens (1x) |
| **Build / Migration Mode** | Daily pages, components, edits (95% of prompts) | **~400 – 900 tokens/prompt (~95% savings)** |
| **Refresh Mode** | Monthly or when `last_updated` > 30 days | ~5,000 – 8,000 tokens (1x) |

---

## 12-Dimension Production Guardrails

| # | Dimension | Production Output |
| :---: | :--- | :--- |
| 1 | `aesthetic` | Layout language & visual hierarchy from live discovery |
| 2 | `palette` | Semantic tokens (`--bg-canvas`, `--bg-surface`, `--text-primary`, `--accent-primary`) + WCAG AA |
| 3 | `typography` | Free Google Fonts / Fontshare pairings + fluid `clamp()` scale |
| 4 | `surface_effect` | Glassmorphism, blur, inner highlights, borders, or matte/brutalist depth |
| 5 | `3d_webgl` | CSS 3D perspective or lazy-loaded Three.js/R3F/Spline + static mobile fallback |
| 6 | `scroll_choreo` | Scroll progress, sticky stacking, pinned scrollytelling, frame scrubbing + `prefers-reduced-motion` |
| 7 | `loader_micro` | Preloaders (<800ms), skeleton states, hover/focus transitions |
| 8 | `navigation_ia` | Sticky/floating navbar, sidebar, `Cmd+K` palette, mobile drawer, skip link |
| 9 | `responsive_grid` | Mobile-first breakpoints, container queries, ≥ 44px touch targets |
| 10 | `interactive_states` | Form validation, empty/loading/error/success states, focus-visible rings |
| 11 | `a11y_cwv` | Keyboard nav, ARIA live regions, lazy-loaded 3D/video for LCP/INP/CLS |
| 12 | `seo_deploy` | Semantic HTML5 landmarks, OpenGraph/Twitter meta, favicon/manifest |

---

## Installation

* **Antigravity / Antigravity IDE (Windows PowerShell):**
  ```powershell
  git clone https://github.com/KSKeerthivasan/UI-Skill.git "$env:USERPROFILE\.agents\skills\modern-ui-architect"
  ```
* **Cursor / Claude Code / macOS & Linux:**
  ```bash
  git clone https://github.com/KSKeerthivasan/UI-Skill.git ~/.agents/skills/modern-ui-architect
  ```

### Repository Structure

```text
UI-Skill/
├── SKILL.md                    # Core router, 5 modes, 4-Gate Funnel, 12D guardrails
├── README.md                   # Project documentation
├── ledger/
│   └── design-ledger.json      # Anti-repeat history + remixable 12D sets
├── references/
│   ├── trend-radar.md          # Engineering cheat sheet (CSS scroll(), R3F, Bento, Glass)
│   ├── font-pairings.md        # Free Google Fonts / Fontshare pairings + clamp() scales
│   └── wcag-tokens.md          # Semantic token rules & WCAG AA contrast guide
└── templates/
    ├── tokens.css              # Starter CSS custom properties + Tailwind v4 @theme bridge
    └── design-system.md        # Starter 12D project design-lock template
```

---

## Contributing

Contributions are welcome! Open a PR to add:
* Production-safe CSS/WebGL/scroll recipes in `references/trend-radar.md`
* Verified free font pairings in `references/font-pairings.md`
* Contrast or accessibility improvements in `references/wcag-tokens.md`

---

## License

MIT License.
