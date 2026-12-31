# Architecture Overview

**RiskControl OS** is intentionally designed as a **single-file, zero-backend, client-side SPA** (`index.html`). All styling, embedded data, application logic, and the interactive Knowledge Graph live in one portable file so anyone can open it locally or host it for free on GitHub Pages.

---

## High-Level Layers

```text
┌────────────────────────────────────────────────────────────────┐
│                        index.html                              │
├────────────────────────────────────────────────────────────────┤
│ 1. Styles (<style>)                                            │
│    • Light-mode CSS custom properties (--bg-*, --accent-*,     │
│      --sev-*, --font-*)                                        │
│    • Responsive layout (sidebar + main views + slide-over)     │
├────────────────────────────────────────────────────────────────┤
│ 2. HTML Shell (<body>)                                         │
│    • Global navigation bar + Left workspace sidebar            │
│    • 5 switchable views (#view-dashboard, #view-graph,         │
│      #view-registry, #view-controls, #view-taxonomy)           │
│    • Slide-over detail panel (#detail-panel + overlay)         │
├────────────────────────────────────────────────────────────────┤
│ 3. Embedded Dataset (<script> #1)                              │
│    • DOMAINS, CT, RISKS, FRAMEWORKS, RISK_FW, FW_REFS          │
├────────────────────────────────────────────────────────────────┤
│ 4. Application Logic & Graph Engine (<script> #2)              │
│    • ALL_RISKS normalization & startup index builder           │
│    • Reactive `state` object & `app` controller                │
│    • `KnowledgeGraph` HTML5 Canvas force-directed engine       │
└────────────────────────────────────────────────────────────────┘
```

---

## Design System

Defined via `:root` CSS custom properties:

- **Palette:** Light enterprise surface (`#F4F6F8` base, `#FFFFFF` cards), teal primary accent (`#0F6E56` / `#10B981`), slate text hierarchy (`#0F172A`, `#475569`, `#94A3B8`).
- **Severity Colors:** Critical (`#DC2626`), High (`#D97706`), Medium (`#EA580C`), Low (`#059669`).
- **Typography:**
  - Display: `Outfit`
  - Body: `Plus Jakarta Sans`
  - Monospace/Badges: `JetBrains Mono`
- **Responsive Breakpoints:**
  - `<= 1100px`: 2-column KPI grid, single-column dashboard cards.
  - `<= 780px`: narrower sidebar (`210px`), global nav links hidden.

---

## Application Lifecycle (`app`)

1. `DOMContentLoaded` calls `app.init()`.
2. `buildIndexes()` flattens `ALL_RISKS` into:
   - `state.allControls` (every control enriched with `parentRisk`, `parentRiskId`, `domain`, `severity`).
   - `state.tagStats` (frequency, critical count, domains per tag).
   - `state.fwStats` (count of risks mapped per framework).
3. `cacheDOM()` stores references to inputs, tables, badges, and panel elements.
4. `bindEvents()` wires sidebar navigation, dashboard tabs, filters, pagination, search inputs, and panel close triggers.
5. `populateFilters()` builds dynamic dropdowns and the sidebar domain list.
6. Initial renders populate Dashboard, Risk Registry, Controls Register, and Tags & Frameworks views.
7. `KnowledgeGraph.init()` sets up canvas listeners (lazy-builds physics graph on first view via `onShow()`).

---

## Cross-Filtering Model

All views share a unified filtering API:

- `app.applyRiskFilter({ domain, severity, framework, tag, status, reset })` updates Registry filters, syncs UI dropdowns and sidebar active state, recomputes `state.filteredRisks`, and switches to the Registry view.
- `app.applyControlFilter({ type, owner, eff, reset })` updates Controls Register filters and switches to the Controls view.

Every clickable bar, donut segment, heatmap cell, tag pill, framework card, and Knowledge Graph node inspector button routes through these two helpers.

---

## Detail Panel & Control Guidance

Clicking any risk or control opens the slide-over `#detail-panel`.

- `getControlSteps(c)` uses explicit `c.implementSteps` and `c.testSteps` when present (e.g., `NEW-001`–`NEW-059`).
- Otherwise, it dynamically generates plain-language **How to Implement** and **How to Test** checklists tailored to the control type (`P`, `D`, `C`, `Dr`), owner, and cadence.

---

## Knowledge Graph Engine (`KnowledgeGraph`)

- **Renderer:** HTML5 2D `<canvas>` scaled by `window.devicePixelRatio`.
- **Node Types:**
  - `Domain` — Hub circles arranged in a ring (colored by `DOMAINS[d].color`).
  - `Risk` — Circles sized & colored by severity (`Critical`, `High`, `Medium`/`Low`).
  - `Framework` — Blue diamonds (`#2563EB`).
  - `Control` — Purple circles (`#7C3AED`).
  - `Tag` — Teal circles (`#0D9488`).
- **Physics Simulation:** Fixed-iteration cooling (`simAlpha`) running:
  - Pairwise repulsion (`520 / d^2`, cutoff `d^2 > 32000`).
  - Spring edges (`targetLen = 85` from Domain hubs, `55` otherwise).
  - Mild center gravity and velocity damping (`0.82`).
- **Interactions:** Scroll zoom (`0.25x`–`3.5x`), canvas pan, node dragging, search focus, hover tooltip, neighbor highlighting, and floating inspector panel.
- **Clutter Control:** In `All Domains` overview mode, optional Control and Tag layers cap edges to the first 2 items per risk; switching to a single domain shows all controls and tags for that domain.
