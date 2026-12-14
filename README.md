# Modern UI Architect (`modern-ui-architect`)

[![License: MIT](https://img.shields.io/badge/License-MIT-teal.svg)](#contributing)
[![Cost: $0](https://img.shields.io/badge/Cost-%240%20No%20Paid%20APIs-brightgreen.svg)](#how-it-works)
[![Compatible: Antigravity | Cursor | Claude Code](https://img.shields.io/badge/Agents-Antigravity%20%7C%20Cursor%20%7C%20Claude%20Code-blue.svg)](#installation)

A **Discovery-First, `$0`-cost, token-efficient UI & Design System skill** for AI coding agents.

Stop getting the same recycled Tailwind templates—and stop burning 20,000+ tokens searching the web on every prompt. `modern-ui-architect` pairs **live Pinterest visual discovery once per project** with a **locked 12-dimension production token system** and an **anti-repeat Design Ledger** (`ledger/design-ledger.json`).

---

## The Problem It Solves

1. **Stale AI Taste:** Static UI skills lag behind modern visual aesthetics, 3D spatial layouts, glass/surface recipes, preloaders, and scroll choreography.
2. **Token Burn:** Running live browser lookups and image analysis on every UI prompt wastes ~15,000–35,000+ tokens per task.
3. **"Every AI Site Looks the Same":** Without memory, agents repeat the same palettes, fonts, and hero layouts across your projects.
4. **Unusable Mockups:** Pretty screenshots often miss WCAG AA contrast, responsive breakpoints, keyboard accessibility, mobile 3D fallbacks, form states, Core Web Vitals, and SEO.

---

## How It Works (4-Gate Selection Funnel)

```mermaid
flowchart LR
    A["Gate 1: 4 Continuous Axes\n(Density, Tone, Interaction, Goal)"] --> B["Gate 2: Anti-Repeat Ledger\n(Exclude used sets in design-ledger.json)"]
    B --> C["Gate 3: Live Pinterest Discovery\n(Multi-angle + Less AI + Video + Visit site)"]
    C --> D["Gate 4: Deployability Filter\n(WCAG AA + Free Fonts + 3D/Scroll Perf)"]
    D --> E["1-Step User Sign-Off\n(Lock tokens.css + design-system.md)"]
```

### 5 Execution Modes
* **`Kickoff Mode` (1x per new site):** Runs the 4-Gate Funnel $\rightarrow$ gets your 1-step sign-off $\rightarrow$ locks `tokens.css` & `design-system.md` and logs the set in `ledger/design-ledger.json`.
* **`Redesign Mode` (1x per existing site):** Audits existing routes, forms, and state/props *first* so nothing breaks $\rightarrow$ runs Kickoff $\rightarrow$ migrates components in place.
* **`Build Mode` (Default, 95% of prompts):** Reads **only** `tokens.css` + `design-system.md` (~400–900 tokens). **Zero** live browser searches.
* **`Live Override Mode`:** Explicitly search live Pinterest/web for one new section and save new engineering recipes back to `references/trend-radar.md`.
* **`Refresh Mode`:** Updates `references/trend-radar.md` when `last_updated` is > 30 days old (or on demand).

---

## Token Budget Comparison

| Workflow Mode | When It Runs | Est. Reference Token Overhead |
| :--- | :--- | :--- |
| **Pure Live-First (Avoided)** | Every UI prompt | ~15,000 – 35,000+ tokens/prompt |
| **Kickoff / Redesign Mode** | 1x per new website or redesign | ~3,000 – 6,000 tokens (1x) |
| **Build / Migration Mode** | Daily pages, components, edits (95% of prompts) | **~400 – 900 tokens/prompt (~95% savings)** |
| **Refresh Mode** | Monthly or when `last_updated` > 30 days | ~5,000 – 8,000 tokens (1x) |

---

## 12-Dimension Production Guardrails

Every Kickoff/Redesign locks all 12 empty slots in `design-system.md` (never a closed menu of styles):

| # | Dimension | What It Locks |
| :---: | :--- | :--- |
| 1 | `aesthetic` | Visual language & layout structure from Pinterest/live discovery |
| 2 | `palette` | Semantic colors (`--bg-canvas`, `--bg-surface`, `--text-primary`, `--accent-primary`) + WCAG AA |
| 3 | `typography` | Free Google Fonts / Fontshare pairings + fluid `clamp()` scale |
| 4 | `surface_effect` | Glassmorphism, blur, inner highlights, borders, or matte/brutalist depth |
| 5 | `3d_webgl` | CSS 3D perspective or lazy-loaded Three.js/R3F/Spline + static mobile fallback |
| 6 | `scroll_choreo` | Scroll progress, sticky stacking, pinned scrollytelling, frame scrubbing + `prefers-reduced-motion` |
| 7 | `loader_micro` | Preloaders (<800ms), skeleton states, hover/focus transitions |
| 8 | `navigation_ia` | Sticky/floating navbar, sidebar, `Cmd+K` palette, mobile drawer, skip link |
| 9 | `responsive_grid` | Mobile-first breakpoints, container queries, $\ge 44\text{px}$ touch targets |
| 10 | `interactive_states` | Form validation, empty/loading/error/success states, focus-visible rings |
| 11 | `a11y_cwv` | Keyboard nav, ARIA live regions, lazy-loaded 3D/video for LCP/INP/CLS |
| 12 | `seo_deploy` | Semantic HTML5 landmarks, OpenGraph/Twitter meta, favicon/manifest |

---

## Installation

### Antigravity / Antigravity IDE (Windows PowerShell)
```powershell
git clone https://github.com/KSKeerthivasan/UI-Skill.git "$env:USERPROFILE\.agents\skills\modern-ui-architect"
```
*(Optional: also link to `$env:USERPROFILE\.gemini\antigravity\skills\modern-ui-architect` if needed.)*

### Cursor / Claude Code / macOS & Linux
```bash
git clone https://github.com/KSKeerthivasan/UI-Skill.git ~/.agents/skills/modern-ui-architect
```

---

## Example Prompts

* **New Website (Auto-Discovery):**
  > *"Use `modern-ui-architect` to kickoff a design system for an AI agent observability SaaS."*
* **New Website (From Your Pinterest Board):**
  > *"Use `modern-ui-architect` with this Pinterest board `<URL>` to design a creative developer portfolio."*
* **Redesign Existing App:**
  > *"Audit and redesign this existing website using `modern-ui-architect` without breaking existing routes or forms."*
* **Remix Past Sets:**
  > *"Combine `palette` from `SET-001` with a new 3D scroll choreography from Pinterest."*
* **Refresh Engineering Recipes:**
  > *"Refresh UI trends in `modern-ui-architect`."*

---

## Repository Structure

```text
UI-Skill/
├── SKILL.md                    # Core router, 5 modes, 4-Gate Funnel, 12D guardrails
├── README.md                   # Documentation & installation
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

Pull requests are welcome! Especially for:
* New production-safe CSS/WebGL/scroll recipes in `references/trend-radar.md`
* Verified free font pairings in `references/font-pairings.md`
