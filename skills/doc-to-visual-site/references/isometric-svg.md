# 2.5D Isometric Inline SVG Diagrams

Use **pure inline `<svg class="stage-svg">`** (never `<canvas>` or WebGL/Three.js) whenever a document section explains specialized architecture, layering, pipelines, topologies, networking, or system states.

## Standard Layer Stack

```xml
<svg class="stage-svg" viewBox="0 0 800 500" role="img" aria-label="System diagram">
  <defs>
    <pattern id="iso-grid" width="56" height="32" patternUnits="userSpaceOnUse">
      <path d="M28 0 L56 16 L28 32 L0 16 Z" fill="none" stroke="var(--line)" stroke-width="0.75" />
    </pattern>
    <radialGradient id="grid-fade" cx="50%" cy="54%" r="48%">
      <stop offset="0%" stop-color="#fff" stop-opacity="1" />
      <stop offset="100%" stop-color="#fff" stop-opacity="0" />
    </radialGradient>
    <mask id="grid-mask">
      <rect width="800" height="500" fill="url(#grid-fade)" />
    </mask>
    <filter id="iso-blur" x="-30%" y="-30%" width="160%" height="160%">
      <feGaussianBlur stdDeviation="8" />
    </filter>
    <filter id="soft-glow" x="-40%" y="-40%" width="180%" height="180%">
      <feGaussianBlur stdDeviation="5" result="blur" />
      <feMerge>
        <feMergeNode in="blur" />
        <feMergeNode in="SourceGraphic" />
      </feMerge>
    </filter>
  </defs>

  <g class="layer-floor" mask="url(#grid-mask)">
    <rect width="800" height="500" fill="url(#iso-grid)" />
  </g>
  <g class="layer-rings"></g>
  <g class="layer-scene"></g>
  <g class="layer-flows"></g>
</svg>
```

## 2:1 Dimetric Projection Helper

```js
const TILE_W = 28;
const TILE_H = 14;

export function iso(x, y, z = 0, cx = 400, cy = 300) {
  return { x: cx + (x - y) * TILE_W, y: cy + (x + y) * TILE_H - z };
}

export function slabPoints(x, y, w, d, h, z = 0, cx = 400, cy = 300) {
  const p = (dx, dy, dz) => iso(x + dx, y + dy, z + dz, cx, cy);
  const top = [p(0, 0, h), p(w, 0, h), p(w, d, h), p(0, d, h)];
  const left = [p(0, d, h), p(w, d, h), p(w, d, 0), p(0, d, 0)];
  const right = [p(w, 0, h), p(w, d, h), p(w, d, 0), p(w, 0, 0)];
  const fmt = (pts) => pts.map((pt) => `${pt.x},${pt.y}`).join(" ");
  return { top: fmt(top), left: fmt(left), right: fmt(right) };
}
```

## Visual Grammar

- **Neutral base slabs**: `--iso-slab-top` / `--iso-slab-left` / `--iso-slab-right` (top brightest, right darkest).
- **Hardware / low-level chips**: dark charcoal `--iso-chip` blocks sitting directly on the base slab.
- **Focal / control layer**: terracotta accent `--iso-accent-top` / `--iso-accent-left` / `--iso-accent-right`.
- **Isolated subsystems / groups**: translucent isometric enclosures (`--iso-group-a`, `--iso-group-b`) outlined with `--iso-group-stroke`.
- **Labels (SVG `viewBox` scale-aware)**: Because an `800×500` SVG often renders at `0.6×–0.9×` inside cards or split layouts, **never** use tiny `10px–11px` font sizes inside `viewBox` units. Use:
  - **Layer / callout tags** (uppercase tracked, `letter-spacing: 0.06em`): `13px–14px` bold.
  - **Primary layer / instance titles** (horizontal bold): `17px–19px` bold.
  - **On-slab badges & footnotes**: `14px–15px` semibold/bold.
  - **Animated flow pills & chip labels**: `13px–14px` bold inside pills at least `30px–34px` tall (`rx: 15–17`) with generous horizontal padding.
  - **Layout tip**: Give `.iso-stage` generous width (full-width above a 2-column control grid, or `max-width: 760px–820px` centered) so the rendered scale stays close to `1:1` and text remains effortlessly legible on desktop and mobile.
- **Animated flow pills**: compact rounded badges (`--iso-pill-bg`, stroke & text `--iso-pill-fg`) animating smoothly along paths (`2.4s–4.5s ease-in-out infinite`). Respect `@media (prefers-reduced-motion: reduce)` by disabling continuous movement.

## 3-Layer Beveled Cables & Traveling Packet Flow (OS Visualized Pattern)

When showing **data flow or pipelines between isometric objects** (modeled after `os-visualized.vercel.app/#/io-subsystem/1`), **avoid bare thin lines or flat SVG `<marker>` arrowheads**. Use **3-layer beveled `<path>` cables** paired with **JS-driven traveling packet pills** via `path.getPointAtLength()`:

### 1. Three-Layer Beveled Connectors (`g.link.link--wire` / `g.link.link--trace`)
Stack 3 identical rounded `<path>` elements inside one `<g>` so every cable reads as a tactile 3D tube:
- **`.w1`** (outer casing / shadow): `stroke: #c8693c; stroke-width: 7.5px; stroke-linecap: round; stroke-linejoin: round; fill: none;`
- **`.w2`** (main body): `stroke: #ee9a66; stroke-width: 5px; stroke-linecap: round; stroke-linejoin: round; fill: none;`
- **`.w3`** (top specular rim, shifted up `translate(0 -1.2)`): `stroke: #f7c19b; stroke-width: 1.4px; stroke-linecap: round; stroke-linejoin: round; fill: none; transform: translate(0, -1.2px);`
- For **on-board / intra-layer traces** (`.link--trace`), use thinner strokes: `.w1` `#a8683a` (`4.2px`), `.w2` `#dc9a5f` (`2.6px`), `.w3` `#f5cfa5` (`0.8px`, shifted `translate(0, -1.2px)`).
- For **optional dashed control / trigger paths** (`.link--gate`), layer `.ln-under` (`#ecd9ca`, `6px`, `opacity: 0.85`) beneath `.ln` (`#9a7b69`, `1.7px`, `stroke-dasharray: 7 6`, `animation: dash-run 1.3s linear infinite` with `@keyframes dash-run { to { stroke-dashoffset: -13px; } }`).
- **Dark mode cables**: darken `.w1` (e.g. `#7e3f24`), keep `.w2` terracotta (`#d6744a`), and soften `.w3` (`#f3b98f`).

### 2. Rounded Isometric Polylines
Route cables along the **2:1 isometric axes** and vertical drops, rounding corners with quadratic `Q` elbows or flattened polyline curves instead of sharp `90°` bends.

### 3. Traveling Data Packet Pills (`.pkt`)
Place `<g class="pkt ...">` elements along each cable and advance them smoothly with `requestAnimationFrame` using `mainPath.getPointAtLength(progress * totalLength)`:
- **Pill markup**: rounded `<rect rx="10" height="20">` with `stroke: #fff; stroke-width: 1.5px` (or dark `#463830` outline on pastel fills) + centered bold label (`font-size: 10.5px–11.5px; font-weight: 700`).
- **Semantic colors**:
  - `.pkt--push` (`#f4cd85`, dark text `#2a221d`): trigger / commit-push event
  - `.pkt--build` (`#e9946d`, dark text `#2a221d`): compile / bundle step
  - `.pkt--data` (`#3f7f86`, white text): artifact / `./dist` / chunks
  - `.pkt--ok` (`#4c8a48`, white text): deploy complete / live
  - `.pkt--manifest` (`#f3eee9`, dark text `#2a221d`): manifest / config fetch
- **Arrival Ping Ring (`.ent.is-pinged .ping-ring`)**: when a packet reaches its destination object, trigger a brief expanding ring (`@keyframes ping { 0% { opacity: 0; transform: scale(1); } 15% { opacity: .95; } to { opacity: 0; transform: scale(1.28); } }` at `0.6s ease-out`).
- **Accessibility**: respect `window.matchMedia('(prefers-reduced-motion: reduce)').matches` by positioning packets at clear static midpoints along each cable instead of looping `requestAnimationFrame`.

### 4. Stage Vignette & Floor Shadows
- Place soft elliptical shadows in `g.layer-floor` with `filter="url(#iso-blur)"` (`stdDeviation="5"`–`"8"`, `fill="#7a4a2a" opacity="0.12"`).
- Add a soft radial mask (`grid-mask`) over the `#iso-grid` diamond pattern so the floor fades cleanly into the background surface.

## When to Use Isometric SVG vs. Other Components

- **Use 2.5D Isometric SVG** **only** when spatial depth, stacking, or physical/logical layering genuinely improves understanding: hardware/VM/OS stacks, multi-tier architecture, packet/data flow across layers, virtualization, storage/cache hierarchies.
- **Use Mermaid (`.blk-mermaid`) instead** for: standard flowcharts, sequence diagrams, ERDs, state machines, and decision trees.
- **Do NOT use any diagram** for: definitions, policies, configuration tables, simple CLI command guides, FAQ lists, or linear checklists — keep those as **Concept Paragraphs**, **Command Blocks**, or **Step-by-Step Solvers** to avoid visual noise.
