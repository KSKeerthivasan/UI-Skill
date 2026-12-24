---
last_updated: 2026-12-14
staleness_threshold_days: 30
---

# Engineering Cheat Sheet (`trend-radar.md`)

> **Rule:** This file does **not** dictate what style to design—live Pinterest discovery does. It provides **production-safe implementation patterns** for modern scroll, 3D, surfaces, and performance.

---

## 1. Scroll Choreography (Lightest-First Decision Ladder)

| Effect | Lightest Implementation | When to Upgrade to JS (Lenis / GSAP / Motion) |
| :--- | :--- | :--- |
| **Scroll Progress / Parallax** | Native CSS `animation-timeline: scroll()` & `view()` | Need Safari/older browser parity or chained timeline callbacks |
| **Pinned Scrollytelling** | `position: sticky; top: <offset>;` inside a tall `min-height: 250vh` container | Multi-track scrubbed choreography (`GSAP ScrollTrigger` with `scrub: true`) |
| **Layered Card Stacking** | `position: sticky; top: calc(80px + var(--i) * 16px);` | Dynamic scale/blur on underlying cards synced to exact scroll progress |
| **Scroll-Scrubbed Frame Sequences** | Preloaded `<canvas>` image sequence + `IntersectionObserver` + `requestAnimationFrame` | Never attach heavy work directly to raw `scroll` events without rAF throttling |
| **Page Transitions** | Native `@view-transition { navigation: auto; }` / `document.startViewTransition()` | Complex shared-element physics across React routes (`Motion` `layoutId`) |

**Mandatory Guardrail:** Always wrap non-essential motion in `@media (prefers-reduced-motion: reduce)` and never hijack scroll on high-density data/governance apps.

---

## 2. 3D & WebGL Deployability Rules

1. **CSS 3D First:** For floating cards, isometric stages, and tilt effects, use `perspective` + `transform-style: preserve-3d` + `translateZ()` (0 KB bundle, instant LCP).
2. **True 3D / Shaders (Three.js / R3F / Spline):**
   * Lazy-load the 3D canvas (`React.lazy` / dynamic `import()`) so initial HTML/text paints immediately.
   * Provide a **static/CSS fallback** on mobile or `prefers-reduced-motion: reduce` to protect battery and Core Web Vitals (INP/LCP).

---

## 3. Surface & Glassmorphism Recipe

```css
.glass-surface {
  background: var(--bg-surface);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border: 1px solid var(--border-glass);
  box-shadow:
    inset 0 1px 0 0 var(--highlight-inner),
    0 24px 48px -12px rgba(0, 0, 0, 0.55);
}
```

---

## 4. Adaptive Bento Grid & Container Queries

```css
.bento-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr));
  gap: clamp(1rem, 2vw, 1.5rem);
}
.bento-card { container-type: inline-size; }
```

---

## 5. Preloaders, Skeletons & Reduced Motion

* Keep preloaders under **800ms** or tie dismissal to `window.load` / first meaningful paint—never block interactive content indefinitely.
* Always include `@media (prefers-reduced-motion: reduce)` to disable spin/pulse/3D transforms and turn sticky stacking into clean static cards.

---

## 6. Dark-Terminal Data Visualization Patterns

* **Area & ROC/PR Curves:** Crisp `#FAFAFA` or emerald `#22C55E` stroke + translucent vertical gradient fade into card surface, faint horizontal gridlines (`rgba(255,255,255,0.06)`), and dark floating hover tooltips.
* **Diverging Attribution / SHAP Bars:** Semantic coral (`#EF4444` positive risk) vs. emerald (`#22C55E` negative/safe) thin rounded bars over faint `rgba(255,255,255,0.05)` tracks with right-aligned `tabular-nums` values.
* **Matrices & Heatmaps:** Rounded cells with dark gaps, stepped tonal ramps, and centered `tabular-nums` counts + percentages.

---

## 7. Architecture Diagrams & Repo Presentation Tooling (`$0`)

* **Diagrams as Code:** `terrastruct/d2` (`.d2` sources $\rightarrow$ custom-themed dark SVGs) or Mermaid for README flowcharts.
* **Monochrome Badges & Stack Icons:** `shields.io` (`flat-square` with `labelColor` + `color` matched to `--bg-canvas`) and `skillicons.dev` (`&theme=dark`).
* **Local Screenshot Framing:** Python Pillow script wrapping `1440x900` browser screenshots in rounded window frames with hairline borders and drop shadows (replaces paid mockup tools).
