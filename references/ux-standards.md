# Enterprise & Modern Web UX Standards (`ux-standards.md`)

> **Rule:** UX is as important as visual UI. Apply these standards across Dimensions #8 (`navigation_ia`), #10 (`interactive_states`), and #11 (`a11y_cwv`) on every new build and redesign.

---

## 1. Native-First Overlays & Transitions (Zero-JS Reliability)

Prefer built-in HTML/CSS primitives before adding heavy JS overlay libraries:
* **Modals & Drawers:** Use native `<dialog>` (built-in top layer, focus trap, and `Esc` dismissal) or `role="dialog"` with `aria-modal="true"`.
* **Popovers, Menus & Tooltips:** Use the **Popover API** (`popover="auto"`, `popovertarget`) for automatic top-layer rendering, light-dismiss on outside click, and `Esc` dismissal.
* **Positioning & Entry Animation:** Use **CSS Anchor Positioning** (`anchor-name` / `position-anchor`) and **`@starting-style`** to animate elements smoothly from `display: none`.
* **Route & State Morphing:** Use the **View Transitions API** (`document.startViewTransition()` / `@view-transition`) with a graceful fallback.

---

## 2. Keyboard & Focus Mastery (WAI-ARIA APG + WCAG 2.2)

* **Macro vs. Micro Navigation:**
  * `Tab` / `Shift+Tab` moves between distinct UI regions (Sidebar $\rightarrow$ Toolbar $\rightarrow$ Table/Main).
  * `ArrowUp` / `ArrowDown` / `ArrowLeft` / `ArrowRight` + `Home` / `End` move *inside* composite widgets (menus, dropdowns, tabs, filter lists, data grid cells) using the **Roving Tabindex** pattern (`tabindex="0"` on active item, `tabindex="-1"` on siblings).
* **Layered `Esc` + Focus Restoration:**
  * Pressing `Esc` closes **only the topmost** open overlay (e.g., dropdown inside a modal) and **programmatically restores focus** to the exact trigger element that opened it.
* **Focus Not Obscured (WCAG 2.2):**
  * Set `scroll-margin-top` on focusable anchors/rows so sticky headers or floating toolbars never cover a focused element.
* **SPA Route Announcements:**
  * On client-side route changes, update `document.title` and move focus to the new `<h1>` or main landmark (`tabindex="-1"`).
* **Skip Link & Focus Ring:**
  * Include a skip-to-content link (`<a class="skip-link" href="#main">`) and a high-contrast `:focus-visible` ring on every interactive control.

---

## 3. Navigation & Wayfinding

* **Logo $\rightarrow$ Home:** Clicking the brand logo/wordmark must always navigate to Home (`/`).
* **Left-Side Drawer / Sidebar:**
  * Highlight the active route clearly; support collapsing to icon-only mode (persisted in `localStorage`) on desktop and `Esc`-dismissible slide-over on mobile.
* **Command Palette (`Cmd/Ctrl + K`):**
  * For dense B2B/SaaS/developer apps, provide a `Cmd/Ctrl + K` quick-jump palette with `ArrowUp`/`ArrowDown` selection, `Enter` to navigate, and `Esc` to close.
* **URL-Synced State:**
  * Sync active tabs, search queries, sort order, and filters to URL query params so browser Back/Forward and shared links preserve exact state.

---

## 4. Enterprise Dashboards, KPI Cards & Data Tables

* **Quiet Chrome & 3-Tier Hierarchy:** Separate sections with subtle tonal shifts and `1px` hairlines rather than heavy shadows. Order from: (1) 3–5 Hero KPIs $\rightarrow$ (2) Trend/Action Charts $\rightarrow$ (3) Detailed Data Table.
* **KPI Cards:**
  * Always use `font-variant-numeric: tabular-nums` so numbers align cleanly.
  * Pair every metric with a delta/trend and time anchor (*vs. last period*); make KPIs clickable to cross-filter the table below when appropriate.
* **Data Tables:**
  * Sticky column headers (`position: sticky; top: 0`) and sticky primary ID/name column on horizontal scroll.
  * Row density toggle (*Compact / Comfortable / Spacious*) for dense workspaces.
  * **Applied Filter Chips:** Display active filters as removable chips above the table with a one-click **"Clear all filters"** action.
  * **Contextual Slide-Over Inspector:** Use a right-side slide-over drawer (`Esc` to close) to inspect/edit a row without losing scroll position.
  * **Intentional States:** Dedicated **Loading (skeleton)**, **Empty (with *"Clear filters"* or *"Create"* CTA)**, and **Error (with retry)** states—never blank space.

---

## 5. Forms, Destructive Actions & Feedback

* Validate inline on blur/submit without wiping user input on error; pair error colors with text and `aria-live="polite"`.
* Require explicit confirmation before irreversible destructive actions.
* Use non-blocking `aria-live="polite"` toast notifications for async feedback.
