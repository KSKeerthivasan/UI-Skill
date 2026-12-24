# Modern UI Architect (`modern-ui-architect`)

> A `$0`-cost, discovery-first UI & Enterprise UX skill for AI coding agents that pulls live Pinterest inspiration once per project, enforces WCAG 2.2 / WAI-ARIA UX standards, locks a non-repeating 12-dimension design system, and publishes verified blueprints to GitHub.

[![License: MIT](https://img.shields.io/badge/License-MIT-teal.svg)](#license)
[![Cost: $0](https://img.shields.io/badge/Cost-%240%20No%20Paid%20APIs-brightgreen.svg)](#why-modern-ui-architect)
[![Agents: Antigravity | Cursor | Claude Code](https://img.shields.io/badge/Agents-Antigravity%20%7C%20Cursor%20%7C%20Claude%20Code-blue.svg)](#installation)

---

## Why Modern UI Architect?

* **Fixes Stale AI Taste:** Explores live Pinterest boards and searches (`Less AI` + `Video` chips, visual similarity, and `"Visit site"` live CSS inspection) at project kickoff.
* **Stops Token Burn (~95% Savings):** Searches live **1x per project**, then runs daily coding (`Build Mode`) from a ~400–900 token lock file.
* **Enterprise UX Built In (`references/ux-standards.md`):** Enforces native `<dialog>` / Popover API / Anchor Positioning, `Esc` layered dismiss + focus restoration, Roving Tabindex (`Arrow` keys inside widgets), Logo $\rightarrow$ Home (`/`), URL-synced filters, `tabular-nums`, and intentional empty/loading/error states.
* **Eliminates "Same-UI Syndrome":** `ledger/design-ledger.json` blocks repeating palettes, fonts, or scroll combos across projects—while letting you remix any element across past sets.
* **Verified Blueprints (`ledger/blueprints/`):** Separates local WIP `ledger/drafts/` (git-ignored) from finalized, code-verified blueprints (`SET-XXX-<slug>.md`) pushed to GitHub only after implementation matches.

---

## Architecture & 6 Execution Modes

```mermaid
flowchart LR
    A["Gate 1: 4 Continuous Axes\n(Density, Tone, Interaction, Goal)"] --> B["Gate 2: Anti-Repeat Ledger\n(Exclude used sets in design-ledger.json)"]
    B --> C["Gate 3: Live Pinterest Discovery\n(Multi-angle + Less AI + Video + Visit site)"]
    C --> D["Gate 4: UX + Deployability Filter\n(WAI-ARIA + OKLCH/WCAG AA + Perf)"]
    D --> E["1-Step User Sign-Off\n(Lock tokens.css + design-system.md)"]
    E --> F["Mode 6: Verify & Publish\n(Diff pins vs code -> Blueprint -> GitHub)"]
```

| Mode | When It Runs | What It Does |
| :--- | :--- | :--- |
| **1. `Kickoff`** | 1x per new site | Saves WIP pins to `ledger/drafts/`, runs 4-Gate Funnel + Sign-Off, locks `tokens.css` & `design-system.md` |
| **2. `Redesign`** | 1x per existing site | Audits existing routes/tables/cards/tabs/filters/logic first $\rightarrow$ Kickoff $\rightarrow$ in-place migration |
| **3. `Build`** | 95% of daily prompts | Reads **only** `tokens.css` + `design-system.md` (~400–900 tokens, **0** live searches) |
| **4. `Live Override`** | Explicit user request | One-off live Pinterest lookup for a single section; promotes new reusable patterns |
| **5. `Refresh`** | Monthly / `last_updated` > 30d | Updates `references/trend-radar.md` with current CSS/WebGL/scroll techniques |
| **6. `Finalize & Publish`** | After build is verified | Runs 4-step Pin-to-Code Verification Gate $\rightarrow$ writes `ledger/blueprints/SET-XXX.md` $\rightarrow$ pushes to GitHub |

---

## Quickstart & Example Prompts

Clone into your agent's skills directory (Windows PowerShell):

```powershell
git clone https://github.com/KSKeerthivasan/UI-Skill.git "$env:USERPROFILE\.agents\skills\modern-ui-architect"
```

* **New Website:** *"Use `modern-ui-architect` to kickoff a design system for an AI observability SaaS."*
* **Redesign Existing App:** *"Audit and redesign this existing website using `modern-ui-architect` without breaking routes, tables, or forms."*
* **Remix Past Sets:** *"Combine `palette` from `SET-001` with the `left-nav-rail-cmdk` and `right-slide-over-inspector-drawer` from `SET-002`."*
* **Finalize Blueprint:** *"Website is complete—verify final pins against the code and publish the blueprint to `UI-Skill`."*

---

## Repository Structure

```text
UI-Skill/
├── SKILL.md                                    # Core router, 6 modes, 4-Gate Funnel, 12D guardrails
├── README.md                                   # Project documentation
├── ledger/
│   ├── design-ledger.json                      # Anti-repeat index, status/feedback, component highlights
│   ├── drafts/                                 # Git-ignored WIP pin explorations
│   └── blueprints/                             # Verified, reproducible website blueprints
│       ├── BLUEPRINT-TEMPLATE.md               # Standard dynamic blueprint schema
│       └── SET-002-sentinel-fraud-detection.md # Real-world Sentinel ML terminal blueprint
├── references/
│   ├── ux-standards.md                         # Enterprise UX, WCAG 2.2, Native CSS APIs, Tables/KPIs/Drawers
│   ├── wcag-tokens.md                          # 3-tier tokens, OKLCH color system, WCAG AA contrast
│   ├── trend-radar.md                          # Engineering cheat sheet (Scroll, 3D, Bento, Data Viz, D2/Shields)
│   └── font-pairings.md                        # Free Google Fonts / Fontshare pairings + clamp() scales
└── templates/
    ├── tokens.css                              # Starter CSS variables + Tailwind v4 @theme bridge
    └── design-system.md                        # Starter 12D project design-lock template
```

---

## Contributing & License

Pull requests are welcome for `references/ux-standards.md`, `references/trend-radar.md`, `references/font-pairings.md`, and `references/wcag-tokens.md`.  
**MIT License.**
