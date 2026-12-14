# Modern UI Architect (`modern-ui-architect`)

A **`$0`-cost, token-efficient, Discovery-First UI & Design System skill** for AI coding agents (**Antigravity**, **Antigravity IDE**, **Cursor**, **Claude Code**).

Instead of relying on stale static UI templates or burning 20,000+ tokens searching the web on every prompt, `modern-ui-architect` pairs **live Pinterest visual discovery at project kickoff** with a **locked 12-dimension production token system** and an **anti-repeat Design Ledger**.

---

## Why This Exists

1. **Solves Stale AI Taste:** Pulls fresh visual direction, 3D spatial concepts, glass/surface recipes, preloaders, and scroll choreography directly from live Pinterest discovery (`Less AI` + `Video` chips, `"Visit site"` live inspection).
2. **~95% Token Savings:** Live discovery runs **1x per project** (Kickoff/Redesign). Daily coding (`Build Mode`) reads only the locked `tokens.css` (~400–900 tokens).
3. **Zero Repeat Designs:** `ledger/design-ledger.json` tracks every 12-dimension set used across projects so no two websites look alike—and lets you **remix** atomic slots across past sets.
4. **Works for Any Domain:** Evaluates products on 4 continuous axes (*Density, Tone, Interaction, Goal*)—from high-trust B2B SaaS & Ad-Governance dashboards to 3D Portfolios, E-commerce, and Fintech.
5. **Deployable Public-Site Quality:** Enforces 12 production guardrails (3D/mobile fallbacks, WCAG AA contrast, keyboard a11y, form/error states, Core Web Vitals, and SEO).

---

## Token Budget Comparison

| Workflow Mode | When It Runs | Est. Reference Token Overhead |
| :--- | :--- | :--- |
| **Pure Live-First (Avoided)** | Every UI prompt | ~15,000 – 35,000+ tokens/prompt |
| **Kickoff / Redesign Mode** | 1x per new website or redesign | ~3,000 – 6,000 tokens (1x) |
| **Build / Migration Mode** | Daily pages, components, edits (95% of prompts) | **~400 – 900 tokens/prompt (~95% savings)** |
| **Refresh Mode** | Monthly or when `last_updated` > 30 days | ~5,000 – 8,000 tokens (1x) |

---

## Package Structure

```text
modern-ui-architect/
├── SKILL.md                    # Core router, 5 modes, 4-Gate Funnel, 12D guardrails
├── README.md                   # Documentation & installation
├── ledger/
│   └── design-ledger.json      # Anti-repeat history + remixable 12D sets
├── references/
│   ├── trend-radar.md          # Engineering cheat sheet (CSS scroll(), R3F, Lenis/GSAP)
│   ├── font-pairings.md        # Free Google Fonts / Fontshare pairings + clamp() scales
│   └── wcag-tokens.md          # Semantic token rules & WCAG AA contrast guide
└── templates/
    ├── tokens.css              # Starter CSS custom properties
    └── design-system.md        # Starter 12D project design-lock template
```

---

## Quick Usage

* **New Website:** *"Kickoff a design system using `modern-ui-architect` for [your product / Pinterest URL]."*
* **Redesign Existing App:** *"Audit and redesign this existing website using `modern-ui-architect`."*
* **Remix Past Sets:** *"Combine `palette` from SET-001 with a new 3D scroll concept from Pinterest."*
* **Update Engineering Recipes:** *"Refresh UI trends in `modern-ui-architect`."*
