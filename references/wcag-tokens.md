# Semantic Color Tokens & WCAG Guardrails (`wcag-tokens.md`)

> **Rule:** Never copy raw hex codes blindly from a Pinterest image into text/background pairs without verifying readability.

---

## 1. 3-Tier Token Architecture (W3C DTCG Aligned)
Structure tokens in 3 clear layers:
1. **Primitive:** Raw color/scale values (e.g., `--obsidian-950: #09090b`).
2. **Semantic:** Contextual roles mapped to primitives:
   * `--bg-canvas`: Primary page background
   * `--bg-surface`: Card / panel / navbar background
   * `--bg-surface-elevated`: Modal / hover / active card surface
   * `--text-primary`: Main headings and body copy
   * `--text-muted`: Secondary labels, captions, metadata
   * `--accent-primary`: Primary CTA, active states, focus rings
   * `--border-subtle`: Hairline dividers (`1px`)
   * `--status-success` / `--status-warning` / `--status-error`: Form & system feedback
3. **Component (Optional):** Scoped overrides (e.g., `--table-row-hover`, `--drawer-backdrop`).

---

## 2. OKLCH Perceptual Color System
* Prefer **`oklch(L C H)`** alongside hex when generating dark/light variants or tonal ramps (`L` = perceptual lightness `0%–100%`, `C` = chroma, `H` = hue `0–360`).
* Because OKLCH lightness is perceptually uniform, equal `L` steps produce predictable **WCAG contrast** across hues (unlike HSL where yellow vs. blue at 50% lightness have vastly different contrast).

---

## 3. WCAG 2.2 AA Contrast Gate
* **Body text (`--text-primary` on `--bg-canvas` / `--bg-surface`):** Minimum **4.5:1** contrast ratio.
* **Large headings / UI components / focus rings:** Minimum **3.0:1** contrast ratio.
* **If a Pinterest palette fails contrast:** Keep the pin's hue/chroma identity and shift lightness (`L` in OKLCH) on `--bg-canvas` or `--text-primary` until it passes.
* **Focus Not Obscured:** Pair `:focus-visible` outlines (`2px solid var(--accent-primary)`) with `scroll-margin-top` so sticky headers never hide focused controls.
