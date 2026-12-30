---
name: doc-to-visual-site
description: >-
  Use ONLY when the user explicitly names `doc-to-visual-site` in their
  request. Convert structured documents (Markdown, notes, specs, runbooks,
  guides) into interactive, warm-editorial visual websites modeled after OS
  Visualized (sidebar TOC, concept paragraphs, dark-espresso code blocks with
  quick-copy buttons, 2.5D isometric inline SVG diagrams, and step-by-step
  issue solvers). Do NOT auto-activate for general documentation, web apps,
  Markdown editing, bug fixes, or Antigravity inline chat widgets.
---

# Doc to Visual Site Skill

Transform plain documents (Markdown, technical notes, SOPs, runbooks, architecture docs, troubleshooting guides) into a cohesive, single-file or static-site **visual documentation website** inspired by **OS Visualized**.

## Content-to-Component Mapping Rules

Every section of the source document must be mapped intentionally to the right UI component:

| Source Document Content | Required UI Component |
| :--- | :--- |
| Document headings (`H1` / `H2` / `H3` / `H4`) | **Left Sidebar TOC** (nested multi-level tree supporting `1.`, `1.1`, `1.1.1` + active state + scroll/progress indicator) |
| Theory, explanations, definitions, context | **Concept Paragraph** (concise `14px` prose, `<strong>` key terms, `kind--concept` badge, optional `.blk-callout` for `Insight.` / `Tip.` / `Warning.`) |
| Shell commands, CLI snippets, configs, code | **Command Block (`.blk-code`)** matching OS Visualized's warm dark-espresso `<pre>` style (`#2d2522` light / `#141211` dark), syntax token classes (`.tok-*`), **plus a quick-copy button** |
| Standard flows, sequences, state machines, ERDs, decision trees | **Mermaid Diagram Block (`.blk-mermaid`)** themed to match the warm cream/charcoal Light & Dark palette |
| Specialized layered architectures, hardware/VM stacks, topologies where spatial depth adds clarity | **2.5D Isometric Inline SVG Diagram** (`svg.stage-svg`) with diamond grid, radial fade, semantic layers, and subtle animated flow pills |
| Troubleshooting, debugging, root-cause fixes, issue-solving guides | **Step-by-Step Solver** (`Step X of N`, numbered pills, `Previous` / `Next` controls, `kind--example` / step badge, completion checkmarks) |

> **Diagram Restraint Rule:** Do **not** force a 2.5D isometric SVG onto content that does not genuinely benefit from spatial/layered visualization (e.g., definitions, config tables, simple checklists, plain CLI guides, linear prose, or basic decision flows better served by **Mermaid** or **Concept Paragraphs**). Only generate a 2.5D diagram when depth, stacking, or spatial topology actually improves comprehension.

## Progressive Reference Files

Read only what you need for the current build:
- **Exact Light/Dark Theme Tokens & Typography**: [references/design-tokens.css](./references/design-tokens.css)
- **Sidebar, Concept Paragraph, Command Block (Copy), Callouts & Step Solver**: [references/components.md](./references/components.md)
- **2.5D Isometric Inline SVG Engine**: [references/isometric-svg.md](./references/isometric-svg.md)

## Workflow

1. **Parse & Structure the Document**
   - Extract the document title, short subtitle, and reading time estimate.
   - Group sections into numbered chapters (`01.`, `02.`, ...) for the sidebar TOC.
   - Tag each section/block by intent: `concept`, `command`, `diagram`, or `solution-steps`.
   - Preserve exact commands, flags, file paths, and expected outputs verbatim from the source document.

2. **Apply Theme Tokens & Shell**
   - Inline or link [references/design-tokens.css](./references/design-tokens.css).
   - Default to `html[data-theme="light"]` with a header toggle switching to `html[data-theme="dark"]` (persist via `localStorage`).
   - Use **Inter** variable font (`100–900`, system sans fallback) and `ui-monospace, SF Mono, Menlo, Consolas, monospace` for commands and shortcuts.
   - Use clean semantic BEM CSS (no Tailwind utility bloat, no neon dark gradients).

3. **Render Components Faithfully**
   - Follow exact HTML/CSS patterns in [references/components.md](./references/components.md) for:
     - Top header (`56px`), search trigger (`Ctrl K`), theme switcher.
     - Left sidebar TOC (`276px`) with nested subsections (`1.`, `1.1`, `1.1.1`) synced with the active section (collapses into a drawer on `<= 899.98px`).
     - Concept paragraphs with bold emphasis and inline code chips (`#f6e9df` light / `#2e2926` dark).
     - Dark-espresso command blocks (`pre.blk.blk-code`) with **one-click Copy button** (`Copy` → `Copied!`, copies raw command lines without `$ ` prompt prefix when appropriate or supports exact snippet copy).
     - **Mermaid blocks (`.blk-mermaid`)** for flowcharts, sequence diagrams, state diagrams, and decision trees.
     - Troubleshooting/solution flows rendered as sequential interactive steps with progress state and bottom stepper / `Previous` & `Next`.

4. **Illustrate Only When Visuals Truly Help**
   - Follow [references/isometric-svg.md](./references/isometric-svg.md) **only** for specialized layered architectures, topologies, or spatial concepts where 2.5D depth adds real clarity.
   - Use **Mermaid** (`.blk-mermaid`) for standard flowcharts, sequence diagrams, ERDs, and state machines.
   - Skip diagrams entirely for simple definitions, reference tables, checklists, or straightforward CLI steps — keep them crisp as **Concept Paragraphs**, **Command Blocks**, or **Step-by-Step Solvers**.
   - Keep both Mermaid and isometric SVGs theme-reactive so toggling dark mode updates colors immediately.

5. **Verify Output**
   - Open or inspect the generated HTML in a browser if possible:
     - Sidebar TOC highlights and navigates to every section correctly.
     - Quick-copy button copies the exact command and shows clear feedback.
     - Both Light (`#fef4ec` cream) and Dark (`#1a1817` charcoal) themes have strong text contrast.
     - Mobile/narrow viewports (`<= 899.98px`) collapse the sidebar into a drawer and stack cards cleanly with no horizontal overflow.
     - All issue-solving guides progress step-by-step with working `Previous` / `Next` controls.
