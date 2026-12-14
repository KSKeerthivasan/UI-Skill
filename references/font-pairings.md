# Typography & Free Font Pairings (`font-pairings.md`)

> **Rule:** Static Pinterest pins rarely reveal exact font files. Classify the pin's typography mood (or inspect computed CSS if a live `"Visit site"` URL exists), then map to a **free Google Fonts / Fontshare pairing** not recently used in `ledger/design-ledger.json`.

---

## Fluid Type Scale (`clamp()`)

```css
:root {
  --text-hero: clamp(2.4rem, 5vw, 4.75rem);
  --text-h2: clamp(1.6rem, 3vw, 2.75rem);
  --text-h3: clamp(1.2rem, 1.8vw, 1.6rem);
  --text-body: clamp(0.95rem, 1.1vw, 1.08rem);
  --text-mono: clamp(0.78rem, 0.9vw, 0.88rem);
}
```

## Mood-to-Font Reference Map (Free & Fast-Loading)

| Visual Mood Observed | Display Font | Body Font | Mono / Data Font | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Spatial / Tech Studio** | `Space Grotesk` | `Inter` | `JetBrains Mono` | 3D/AI tools, modern SaaS |
| **Architectural / Kinetic** | `Syne` | `Plus Jakarta Sans` | `IBM Plex Mono` | Portfolios, creative agencies |
| **Editorial / Luxury** | `Instrument Serif` | `Inter` | `Geist Mono` | Fashion, architecture, case studies |
| **High-Density SaaS / Data** | `Geist` / `Plus Jakarta Sans` | `Inter` | `JetBrains Mono` | Governance, fintech, analytics |
| **Tactile Brutalist** | `Bricolage Grotesque` | `DM Sans` | `Space Mono` | Bold launches, indie products |
| **Clean Geometric** | `Outfit` | `Manrope` | `Fira Code` | E-commerce, consumer apps |

*Always load only needed weights (`400;500;600;700`) with `display=swap`.*
