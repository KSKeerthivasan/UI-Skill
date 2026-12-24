# `SET-002` — Sentinel (Fraud Detection Analytics Terminal) Blueprint

* **Set ID:** `SET-002`
* **Status:** `approved`
* **Website Purpose:** Real-time ML Fraud Detection Analytics Terminal for inspecting transactions, scoring risk, comparing models (XGBoost vs. Random Forest), and viewing SHAP explainability.
* **Verified Against:** `e:\ME\Amazon Summer School\Fraud-Detection\docs\DESIGN_AND_TOOLS.md` & live QA (`http://127.0.0.1:5173`, 8/8 checks, `1440×900` screenshots).

---

## 1. 4-Axis Domain Profile
* **Density:** Dense Data / Tables & Charts
* **Tone:** Clinical / High-Trust Obsidian Terminal
* **Interaction:** Fast Click-and-Scan + Slide-Over Inspector Drawer (no scroll-hijacking)
* **Goal:** SaaS Analytics & Risk Scoring Workflow

---

## 2. Locked 12-Dimension Summary
1. **`aesthetic`:** Clinical Monochrome Obsidian Analytics Terminal
2. **`palette`:** Obsidian `#09090B` canvas, `#111113` flat cards, `1px rgba(255,255,255,0.07)` hairlines; Emerald `#22C55E` & Coral `#EF4444` strictly for status/risk signals
3. **`typography`:** Clean sans UI + `tabular-nums` monospace IDs & metrics
4. **`surface_effect`:** Quiet chrome flat surfaces with `1px` hairline borders (no heavy drop shadows)
5. **`3d_webgl`:** None (prioritizes instant data scanning & 60fps chart rendering)
6. **`scroll_choreo`:** Sticky headers + smooth hover/drawer transitions (zero scroll-hijacking)
7. **`loader_micro`:** Startup chart caching + dark hover tooltips + leading-dot status pills
8. **`navigation_ia`:** Left navigation rail (`Platform` / `Analytics` groups), monochrome charcoal active pill, embedded `Search... ⌘K`, inset bottom `System Status` card, right-side slide-over inspector drawer
9. **`responsive_grid`:** Left rail + top KPI strip + dense queue/chart grid (`1440×900` verified)
10. **`interactive_states`:** Inline status dropdowns, pill filter buttons, sortable chevrons, slide-over row inspection without leaving the table
11. **`a11y_cwv`:** WCAG AA contrast on obsidian dark, `tabular-nums`, cached chart endpoints
12. **`seo_deploy`:** Custom obsidian shield `favicon.svg` (eliminates 404), Docker / Compose & GitHub Actions CI

---

## 3. Dynamic Element-by-Element Pin & Implementation Map (Shipped)

### Round 1 — Layout, Sidebar, Tables, Filters & Palette
| Element | Pin Title / Description | Pin URL | Borrowed Pattern | Exact Implementation Details |
| :--- | :--- | :--- | :--- | :--- |
| **Palette & Left Sidebar (Primary)** | Clinical Dark Mode Analytics Terminal | https://in.pinterest.com/pin/350577152266452519/ | `#09090B` canvas, `#111113` flat cards, `1px rgba(255,255,255,0.07)` hairlines, active pill, `Search... ⌘K`, `Platform`/`Analytics` groups, `System Status` card | Implemented in Tailwind 3.4 dark tokens; emerald `#22C55E` / coral `#EF4444` reserved strictly for status pills |
| **Overall Layout** | Pacbuck Fintech Dashboard UI | https://in.pinterest.com/pin/1140114461956597535/ | Left navigation rail + top KPI strip + dense transaction queue | 3-tier hierarchy: rail + KPI strip + dense queue |
| **Inspector Drawer** | Right-Side Details Drawer Fintech UI | https://in.pinterest.com/pin/1128714725385903249/ | Slide-over right master–detail drawer | Inspect & score transactions without navigating away from the table |
| **Data Table** | Reservations Dark Data Table | https://in.pinterest.com/pin/444660163238856065/ | Hairline row dividers, tabular monospace IDs, inline anomaly signal bars, leading-dot status pills | Applied to transaction queue rows with `tabular-nums` |
| **Table Toolbar** | Data Table UI Design Guide | https://in.pinterest.com/pin/781656079094608937/ | Top filter toolbar, search input, class filter pills, status tags | Toolbar above transaction table |
| **Table Headers** | Dashboard Data Table (Boltstack.dev) | https://in.pinterest.com/pin/818670038554006609/ | Uppercase muted headers, sortable chevrons, clean hover separation | Sortable column headers |
| **Controls & CTA** | Data Table UI (Dark) — Shaumitra Dutta | https://in.pinterest.com/pin/219691288069369485/ | Airy row padding, pill filter buttons, high-contrast primary CTA | Filter pills + primary action buttons |
| **Dropdown Filters** | Big Data Tasks Dark Table | https://in.pinterest.com/pin/1147010598890593625/ | Inline status dropdowns with colored dot indicators | Status filter dropdowns |

### Round 2 — Dark-Terminal Graphs, Heatmaps & SHAP Visuals
| Element | Pin Title / Description | Pin URL | Borrowed Pattern | Exact Implementation Details |
| :--- | :--- | :--- | :--- | :--- |
| **ROC / Area Curves** | Clinical Dark Analytics Terminal | https://in.pinterest.com/pin/350577152266452519/ | `#FAFAFA` stroke + soft vertical gradient fade, faint guides, dark hover tooltip | Recharts 2.15 ROC & PR Area Charts |
| **Spline Area Curve** | Line Chart UI Design Tips & Tricks | https://in.pinterest.com/pin/251005379225753191/ | Translucent area wash fading into `#111113`, tabular metric badges | Recharts Threshold Sensitivity Line Chart |
| **Multi-Series Curve** | Dark Dashboard Free UI Kits | https://in.pinterest.com/pin/219691288069228633/ | Muted emerald `#22C55E` + silver/white line pairing in hairline dark panels | Calibration Curve & multi-series comparisons |
| **Confusion Matrix** | GitHub — `williamtroup/Heat.js` | https://in.pinterest.com/pin/424816177368936336/ | Rounded dark-gap heatmap cells with stepped emerald tonal ramp | Confusion Matrix panel |
| **Matrix + Factors** | Real-Time Cohort Sentiment | https://in.pinterest.com/pin/596797388165022286/ | Centered `tabular-nums` counts + `%` inside rounded tonal cells | Matrix cell formatting & attribution rows |
| **Feature Importance** | Dark Mode Design & Monochrome UI | https://in.pinterest.com/pin/285204588900493137/ | Thin rounded silver/white horizontal bars over `rgba(255,255,255,0.05)` tracks | Global feature importance bars |
| **Horizontal Strips** | Stunning Dark Dashboards | https://in.pinterest.com/pin/285204588900185963/ | Compact rounded horizontal bar rows with hairline separators | Benchmark bar strips |
| **SHAP Diverging Bars** | Dark Crimson/Silver Attribution Terminal | https://in.pinterest.com/pin/336995984604467840/ | Coral `#EF4444` (`+Fraud`) vs emerald `#22C55E` (`−Legit`) thin bars | Local & global SHAP diverging attribution |
| **Model Radar** | Dark Dual-Series Radar Comparison | https://in.pinterest.com/pin/340232946872452462/ | Faint concentric hairline rings comparing XGBoost (`#22C55E`) vs Random Forest (`#EF4444`) | Recharts Model Radar |

### Evaluated Only (Not Shipped)
* `https://in.pinterest.com/pin/333829391151922550/` (Light mode alternative — skipped in favor of dark obsidian terminal)
* `pin/187180928261221983`, `pin/1134625699898812809`, `pin/990932724272275856`, `pin/789818853410009665`, `pin/461196818107986508` (Early color palette exploration — superseded by Pin `350577152266452519`)

---

## 4. Tech Stack & Presentation Tooling
* **Frontend:** React 18, TypeScript, Vite 6, Tailwind CSS 3.4, Lucide React, Recharts 2.15
* **Backend & ML:** FastAPI, Pydantic v2, Uvicorn, XGBoost 3.2, scikit-learn, imbalanced-learn (SMOTE), SHAP (`TreeExplainer`), Pandas, NumPy
* **Diagrams & Repo Polish:** `terrastruct/d2` (`.d2` $\rightarrow$ dark-obsidian SVGs), `shields.io` (`labelColor=09090B&color=1C1C1F&style=flat-square`), `skillicons.dev` (`&theme=dark`), and Python Pillow (`1440×900` macOS browser frame wrapper)
