# Components Specification

Model all UI components directly after OS Visualized, plus the **quick-copy command button** enhancement requested for CLI/code snippets.

---

## 1. Shell & Sidebar Table of Contents (`.sidebar`)

Use a 3-region desktop shell (`header` `56px`, `sidebar` `276px`, main `workspace` + optional right `rail` `360px`, sticky bottom `lessonbar` `64px` on step-by-step views).

- **Header (`.header`)**:
  - Left: isometric brand cube SVG + doc title & short subtitle.
  - Right: `Search…` (`Ctrl K` monospace hint) + Light/Dark theme toggle button (`data-theme="light"` / `"dark"`).
  - Compact viewports (`<= 899.98px`): show `"Contents"` hamburger button to open `.sidebar` as an off-canvas drawer.
- **Sidebar TOC (`.sidebar`)**:
  - Lists all main document headings grouped into collapsible **multi-level** chapters supporting nested numbering (`1.`, `1.1`, `1.1.1`).
  - Use subtle hairline vertical guide lines (`border-left: 1px solid var(--line)`) to show nesting depth without visual clutter.
  - Active item at any level uses `background: var(--accent-wash)`, `color: var(--accent-ink)`, `border-radius: var(--r-sm)`, `font-weight: 600`.
  - Footer shows reading progress (`Progress · X / N`) with a slim rounded track and `var(--accent)` fill.

```html
<nav class="toc" aria-label="Document table of contents">
  <details class="toc-chapter" open>
    <summary class="toc-chapter__head">
      <span class="toc-num">1.</span>
      <span class="toc-label">Architecture Overview</span>
    </summary>
    <ul class="toc-list toc-list--l2">
      <li>
        <a class="toc-item is-active" href="#sec-1-1">
          <span class="toc-num">1.1</span>
          <span>Request Lifecycle</span>
        </a>
        <ul class="toc-list toc-list--l3">
          <li>
            <a class="toc-item" href="#sec-1-1-1">
              <span class="toc-num">1.1.1</span>
              <span>Edge Routing Rules</span>
            </a>
          </li>
          <li>
            <a class="toc-item" href="#sec-1-1-2">
              <span class="toc-num">1.1.2</span>
              <span>Retry &amp; Fallback</span>
            </a>
          </li>
        </ul>
      </li>
      <li>
        <a class="toc-item" href="#sec-1-2">
          <span class="toc-num">1.2</span>
          <span>Caching Strategy</span>
        </a>
      </li>
    </ul>
  </details>
</nav>
```

```css
.toc-chapter__head {
  display: flex;
  align-items: center;
  gap: 7px;
  padding: 7px 10px;
  font-size: 13.5px;
  font-weight: 650;
  color: var(--ink-strong);
  cursor: pointer;
  list-style: none;
  border-radius: var(--r-sm);
}
.toc-chapter__head::-webkit-details-marker { display: none; }

.toc-list {
  list-style: none;
  margin: 2px 0 4px;
  padding: 0;
}
.toc-list--l2 {
  margin-left: 14px;
  padding-left: 10px;
  border-left: 1px solid var(--line);
}
.toc-list--l3 {
  margin-left: 12px;
  padding-left: 10px;
  border-left: 1px solid var(--line-soft);
}

.toc-item {
  display: flex;
  align-items: baseline;
  gap: 6px;
  padding: 5px 9px;
  border-radius: var(--r-sm);
  font-size: 13px;
  line-height: 1.35;
  color: var(--ink-muted);
  text-decoration: none;
  transition: background 0.15s ease, color 0.15s ease;
}
.toc-list--l3 .toc-item {
  font-size: 12.3px;
  padding: 4px 8px;
}
.toc-item:hover {
  background: var(--surface-sunken);
  color: var(--ink-strong);
}
.toc-item.is-active {
  background: var(--accent-wash);
  color: var(--accent-ink);
  font-weight: 600;
}
.toc-num {
  font-family: var(--font-mono);
  font-size: 0.88em;
  color: var(--ink-meta);
  flex-shrink: 0;
}
.toc-item.is-active .toc-num {
  color: var(--accent-ink);
}
```

---

## 2. Concept Paragraph (`.card.step-card` / `.step-card__body`)

Every heading/section in the TOC opens with concise, readable **concept paragraphs**.

```html
<section class="card step-card">
  <header class="step-card__head">
    <span class="step-card__count">Section 1 of 6</span>
    <span class="kind kind--concept"><span class="kind__text">Concept</span></span>
  </header>
  <div class="step-card__view" aria-live="polite">
    <div class="step-card__content">
      <h2 class="step-card__title">How request routing works</h2>
      <div class="step-card__body">
        <p>Incoming traffic enters the <strong>edge gateway</strong> before reaching any internal service. Routing rules match on path prefix and headers.</p>
        <p>Inline identifiers like <code>/api/v1</code> use a warm tinted pill so they stand out cleanly inside prose.</p>
      </div>
    </div>
  </div>
</section>
```

CSS rules:
```css
.card {
  border: 1.5px solid var(--card-line);
  border-radius: var(--r-lg);
  background: var(--surface);
  box-shadow: var(--card-shadow);
}

.step-card {
  display: flex;
  flex-direction: column;
  padding: 15px 0 0;
  overflow: hidden;
}

.step-card__head {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 12px;
  padding: 0 16px 0 18px;
}

.step-card__count {
  font-size: 12.5px;
  font-weight: 550;
  letter-spacing: 0.01em;
  color: var(--ink-meta);
}

.kind {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  height: 24px;
  padding: 0 10px;
  border-radius: var(--r-pill);
  font-size: 12px;
  font-weight: 650;
}
.kind::before {
  content: "";
  width: 6px;
  height: 6px;
  border-radius: 50%;
  background: currentColor;
}
.kind--concept  { color: var(--kind-concept-fg);  background: var(--kind-concept-bg); }
.kind--example  { color: var(--kind-example-fg);  background: var(--kind-example-bg); }
.kind--solution { color: var(--kind-solution-fg); background: var(--kind-solution-bg); }

.step-card__view { padding: 0 18px 18px; overflow: hidden auto; scrollbar-width: thin; scrollbar-color: var(--scroll-thumb) transparent; }
.step-card__title { color: var(--ink-strong); font-size: 19px; font-weight: 700; line-height: 1.25; letter-spacing: -0.022em; margin: 13px 0 8px; }
.step-card__body p { margin: 0; font-size: 14px; line-height: 21.5px; color: var(--ink-body); }
.step-card__body p + p { margin-top: 8px; }
.step-card__body strong { font-weight: 650; color: var(--ink-body-strong); }

.step-card__body code,
.blk code {
  background: var(--inline-code-bg);
  border-radius: 5px;
  padding: 1px 5px;
  font-family: var(--font-mono);
  font-size: 0.9em;
  overflow-wrap: anywhere;
}
```

### Callout Block (`.blk-callout`)
Use for `Insight.`, `Tip.`, or `Warning.` notes beneath concept paragraphs:
```css
.blk { margin-top: 14px; }
.blk-callout {
  display: flex;
  gap: 10px;
  border-radius: var(--r-md);
  padding: 11px 13px 11px 12px;
  border: 1px solid var(--callout-border);
  background: var(--callout-bg);
  font-size: 13.5px;
  line-height: 20px;
  color: var(--ink-body);
}
.blk-callout.is-insight { border-left: 3px solid var(--accent); }
.blk-callout.is-tip     { border-left: 3px solid var(--kind-example-fg); }
.blk-callout.is-warning { border-left: 3px solid #c9563c; }
```

---

## 3. Command / Code Block with Quick Copy (`.blk-code-wrap` + `pre.blk.blk-code`)

Exact visual style extracted from `#app > div > main > aside.rail > section.card.step-card > div > div > pre` on `os-visualized.vercel.app/#/inside-the-computer/6` — dark espresso in light mode (`#2d2522`), deeper charcoal with subtle inset hairline in dark mode (`#141211` + `inset 0 0 0 1px #2f2a27`) — **enhanced with a clean quick-copy button**:

```html
<div class="blk blk-code-wrap">
  <span class="blk-code__meta">sh</span>
  <button class="blk-code__copy" type="button" aria-label="Copy command" data-copy="nproc">
    <span class="blk-code__copy-label">Copy</span>
  </button>
  <pre class="blk-code" data-lang="sh"><code>$ <span class="tok-f">nproc</span>
<span class="tok-n">4</span></code></pre>
</div>
```

> **Overflow & Overlap Guard:** Put grid tracks wrapping cards or `.blk-code-wrap` on `grid-template-columns: minmax(0, 1fr)` (never bare `1fr`), and give grid/flex children `min-width: 0; max-width: 100%`. Keep the dark-espresso surface and `overflow: hidden` on `.blk-code-wrap` so horizontal scrolling stays inside `.blk-code` and never collides with `.blk-code__meta` or `.blk-code__copy`.

```css
.blk-code-wrap {
  position: relative;
  margin: 14px 0 0;
  min-width: 0;
  max-width: 100%;
  background: var(--code-bg);
  border-radius: var(--r-code);
  box-shadow: var(--code-shadow);
  overflow: hidden;
}

.blk-code__meta {
  position: absolute;
  top: 7px;
  left: 14px;
  font-family: var(--font-mono);
  font-size: 10.5px;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: rgba(243, 233, 225, 0.5);
  line-height: 22px;
  pointer-events: none;
}

.blk-code {
  margin: 0;
  width: 100%;
  min-width: 0;
  background: transparent;
  color: var(--code-fg);
  border: 0;
  padding: 11px 64px 11px 13px; /* Extra right padding when no .blk-code__meta bar is used */
  font-family: var(--font-mono);
  font-size: 12.3px;
  line-height: 1.65;
  overflow-x: auto;
  scrollbar-width: thin;
  scrollbar-color: var(--code-scroll) transparent;
}

/* When a language label (.blk-code__meta) is present, reserve a dedicated top bar */
.blk-code-wrap:has(.blk-code__meta) .blk-code {
  padding: 36px 14px 13px 14px;
}

.blk-code-wrap:has(.blk-code__meta)::before {
  content: "";
  position: absolute;
  top: 32px;
  left: 0;
  right: 0;
  height: 1px;
  background: rgba(243, 233, 225, 0.08);
  pointer-events: none;
}

.blk-code code {
  display: block;
  width: max-content;
  min-width: 100%;
  font-size: inherit;
  background: transparent;
  padding: 0;
  border-radius: 0;
  color: inherit;
  overflow-wrap: normal;
}

.blk-code__copy {
  position: absolute;
  top: 5px;
  right: 7px;
  z-index: 2;
  display: inline-flex;
  align-items: center;
  gap: 5px;
  height: 22px;
  padding: 0 8px;
  border: 1px solid rgba(243, 233, 225, 0.16);
  border-radius: 6px;
  background: rgba(243, 233, 225, 0.08);
  color: #f3e9e1;
  font-family: var(--font-sans);
  font-size: 11px;
  font-weight: 550;
  cursor: pointer;
  transition: background 0.15s ease, border-color 0.15s ease;
}

.blk-code__copy:hover {
  background: rgba(243, 233, 225, 0.16);
  border-color: rgba(243, 233, 225, 0.28);
}

.blk-code__copy.is-copied {
  color: #a3d59e;
  border-color: rgba(163, 213, 158, 0.45);
  background: rgba(120, 190, 120, 0.16);
}
```

### Quick-Copy JS Behavior
Always copy **only the runnable command** (store it in `data-copy` so prompt symbols like `$ ` and sample outputs like `4` are excluded automatically):

```js
document.addEventListener("click", async (e) => {
  const btn = e.target.closest(".blk-code__copy");
  if (!btn) return;
  const wrap = btn.closest(".blk-code-wrap");
  const text = btn.dataset.copy ?? wrap.querySelector("code")?.textContent?.trim() ?? "";
  try {
    await navigator.clipboard.writeText(text);
  } catch {
    const ta = Object.assign(document.createElement("textarea"), { value: text });
    document.body.appendChild(ta);
    ta.select();
    document.execCommand("copy");
    ta.remove();
  }
  const label = btn.querySelector(".blk-code__copy-label");
  btn.classList.add("is-copied");
  if (label) label.textContent = "Copied";
  setTimeout(() => {
    btn.classList.remove("is-copied");
    if (label) label.textContent = "Copy";
  }, 1600);
});
```

---

## 4. Mermaid Diagram Block (`.blk-mermaid`)

Use **Mermaid** for standard **flowcharts, sequence diagrams, state machines, ERDs, and decision trees** where a crisp 2D relational diagram is clearer and faster to maintain than a 2.5D isometric scene.

```html
<figure class="blk blk-mermaid">
  <div class="mermaid" data-source="flowchart LR&#10;  A[Client] --> B[Gateway]&#10;  B --> C{Cache Hit?}&#10;  C -- Yes --> D[Return]&#10;  C -- No --> E[Origin]">
flowchart LR
  A[Client] --> B[Gateway]
  B --> C{Cache Hit?}
  C -- Yes --> D[Return]
  C -- No --> E[Origin]
  </div>
  <figcaption class="blk-mermaid__caption">Request routing decision flow</figcaption>
</figure>
```

```css
.blk-mermaid {
  margin: 14px 0 0;
  padding: 16px;
  border: 1.5px solid var(--mermaid-border);
  border-radius: var(--r-lg);
  background: var(--mermaid-bg);
  overflow-x: auto;
}

.blk-mermaid .mermaid {
  display: flex;
  justify-content: center;
  min-width: 0;
}

.blk-mermaid svg {
  max-width: 100%;
  height: auto;
}

.blk-mermaid__caption {
  margin-top: 10px;
  text-align: center;
  font-size: 12px;
  color: var(--ink-meta);
}
```

### Theme-Synced Mermaid Initialization
Re-render Mermaid whenever `html[data-theme]` toggles so Light & Dark colors stay cohesive with OS Visualized:

```js
function renderMermaidForTheme() {
  if (!window.mermaid) return;
  const isDark = document.documentElement.dataset.theme === "dark";
  mermaid.initialize({
    startOnLoad: false,
    theme: "base",
    fontFamily: 'Inter, ui-sans-serif, system-ui, sans-serif',
    themeVariables: isDark
      ? {
          background: "#211e1c",
          primaryColor: "#282422",
          primaryBorderColor: "#d6744a",
          primaryTextColor: "#f6f1ec",
          lineColor: "#9c938d",
          secondaryColor: "#29211d",
          tertiaryColor: "#1a1817",
          edgeLabelBackground: "#211e1c",
        }
      : {
          background: "#fef6f0",
          primaryColor: "#f8e9dd",
          primaryBorderColor: "#cf7b57",
          primaryTextColor: "#1d1c1b",
          lineColor: "#8a7d74",
          secondaryColor: "#fdf0e6",
          tertiaryColor: "#fef4ec",
          edgeLabelBackground: "#fef6f0",
        },
  });
  document.querySelectorAll(".blk-mermaid .mermaid").forEach((el) => {
    const src = el.dataset.source || el.textContent;
    el.dataset.source = src;
    el.removeAttribute("data-processed");
    el.textContent = src;
  });
  mermaid.run({ querySelector: ".blk-mermaid .mermaid" });
}
```

---

## 5. Step-by-Step Solution Solver (`.learn-card` + `.stepper`)

Whenever the document describes **solving an issue, debugging, incident recovery, or multi-step procedures**, present it as an interactive step flow:

1. **Checklist / Progress Card (`.card.learn-card`)**:
   - Lists every resolution step (`ol.goals` → `li.goal`), marking completed steps `.is-done` with a `16×16` circular badge (`background: var(--goal-done)`) and white checkmark SVG.
   - Displays compact counter (`3/5`) on the right.
2. **Active Step Card (`.card.step-card`)**:
   - Shows `Step X of N` + `.kind--solution` badge.
   - Includes the concise **concept/diagnosis paragraph**, exact **command block with quick copy**, and an optional **expected outcome / verification callout**.
3. **Bottom Lesson Bar (`footer.lessonbar`)**:
   - Left: issue/guide title + estimated time.
   - Center: `.stepper` numbered pills (active pill expands to show its short title, e.g., `2 Check Logs`).
   - Right: `Previous` (hairline) and `Next` (accent terracotta fill) buttons.
   - Support keyboard navigation (`ArrowLeft` / `ArrowRight`) when focus is not inside an input.
