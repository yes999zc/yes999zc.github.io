# Design System: `*.bakeyzhang.dev` — Architectural Specification Folio & Systems Instrument
**Scope:** Shared visual architecture across `bakeyzhang.dev` (Researcher Hub), `mcpsifter.bakeyzhang.dev` (Developer Tool & Benchmark Surface), and `psd.bakeyzhang.dev` (Technical Architecture Specification).

---

## 1. Visual Theme & Atmosphere

The `*.bakeyzhang.dev` family rejects both generic SaaS card-kits and AI-generated editorial clichés (warm cream paper with terracotta accents, dark-mode neon gradients, tracked all-caps kickers, and uniform icon-card grids). Instead, it draws from **Swiss technical specification folios and laboratory network instruments**: cool mineral paper in daylight, deep drafting slate in low light, disciplined typographic hierarchy, high-density tabular precision, and structural lines that carry real information rather than ornament.

All three surfaces share one coherent palette, spacing rhythm, accessibility floor, and modern web platform baseline, while calibrating their register to each surface's primary job:

| Surface | Mode | Display Voice | Signature Accent | Primary Job |
| :--- | :--- | :--- | :--- | :--- |
| **`bakeyzhang.dev`** | Experience (Calm Index) | `Source Serif 4` | Prussian Cobalt (`#1E40AF` / `#60A5FA`) | Orient visitors across Bakey Zhang's open-source AI architecture & agent infrastructure mainline in one viewport. |
| **`mcpsifter.bakeyzhang.dev`** | Persuade (Developer Instrument) | `Schibsted Grotesk` | Precision Verdigris (`#0A6B63` / `#2DD4BF`) | Present `mcp-sifter` as a universal zero-training MCP routing & runtime safety proxy, provide 30-second setup, explain its 5 core mechanisms, and ground claims in cross-catalog benchmarks. |
| **`psd.bakeyzhang.dev`** | Read (Technical Specification) | `Source Serif 4` | Prussian Cobalt (`#1E40AF` / `#60A5FA`) + Verdigris cross-links | Present the PSD 2.0 scalable static-KV architecture, 3-pillar pure-CPU verification suite, Apple MLX runtime baseline, and `v1.3.1` postmortem archive with monograph clarity. |

---

## 2. Color Palette & Roles

Every color token is declared via CSS `light-dark(light, dark)` under `:root { color-scheme: light dark; }` so native browser chrome, scrollbars, and colors follow OS preference by default and respect explicit user override without FOUC.

### Neutrals (Cool Mineral Paper ↔ Deep Drafting Slate)
* **Cool Architectural Paper / Deep Drafting Slate** (`#F4F7FA` light / `#0C121E` dark) — Primary page canvas (`--bg`).
* **Pure Crisp Sheet / Elevated Slate** (`#FFFFFF` light / `#131C2E` dark) — Primary reading sheets, interactive panels, and tables (`--surface`).
* **Drafting Wash / Recessed Band** (`#EAF0F6` light / `#192438` dark) — Subtle structural bands, table headers, and alternating rows (`--surface-subtle`).
* **Specification Well / Terminal Slate** (`#EDF2F7` light / `#0E1625` dark) — Code blocks, CLI snippets, and verbatim JSON panels (`--surface-code`).
* **Graphite Ink / Crisp Cloud** (`#111827` light / `#EEF2F7` dark) — Primary headings and body prose (`--ink`, contrast > 13:1).
* **Slate Ink / Muted Cloud** (`#334155` light / `#C4D0E0` dark) — Secondary prose, descriptions, and table cells (`--ink-secondary`, contrast > 7.5:1).
* **Technical Steel / Drafting Gray** (`#506075` light / `#8EA0B8` dark) — Captions, footnotes, and auxiliary metadata (`--ink-muted`, contrast ≥ 4.8:1).
* **Drafting Rule / Slate Hairline** (`#D5DFEA` light / `#243248` dark) — Primary structural borders and table dividers (`--border`).
* **Strong Rule / Focus Border** (`#B6C5D6` light / `#354764` dark) — Emphasized dividers, hover borders, and control outlines (`--border-strong`).

### Semantic Accents
* **Prussian Blueprint Cobalt** (`#1E40AF` light / `#60A5FA` dark; wash `#EFF4FF` / `rgba(96, 165, 250, 0.12)`) — Primary architectural identity, monograph links, active navigation indicators on `bakeyzhang.dev` and `psd.bakeyzhang.dev` (`--cobalt`).
* **Precision Verdigris** (`#0A6B63` light / `#2DD4BF` dark; wash `#ECFDF9` / `rgba(45, 212, 191, 0.12)`) — Primary developer action buttons, verified improvement deltas, live funnel stage highlights on `mcpsifter.bakeyzhang.dev` (`--verdigris`).
* **Brass Ochre** (`#9A4A0B` light / `#F59E0B` dark; wash `#FFF8EB` / `rgba(245, 158, 11, 0.12)`) — Strictly reserved for guard escalations (`ASK`), scope caveats, and in-progress research markers (`--ochre`).
* **Signal Crimson** (`#B42318` light / `#F87171` dark; wash `#FEF2F2` / `rgba(248, 113, 113, 0.12)`) — Strictly reserved for retrieval ceilings, red-team attacks, and failure callouts (`--crimson`).

### Printed Diagram Plate Rule
Technical SVG diagrams authored on `#F8FAFC` paper stay mounted inside a crisp **Printed Engineering Plate** frame (`background: #F8FAFC; border: 1px solid var(--border-strong);`) in both light and dark modes (lightly toned to `filter: brightness(0.95) contrast(1.02)` in dark mode) so fine linework and dark ink labels retain 100% contrast without crude color inversion.

---

## 3. Typography Rules

Zero training-data cliché typefaces (`Newsreader`, `IBM Plex`, `Space Grotesk`, `Inter` display, `DM Sans`, `Plus Jakarta Sans`).

* **Editorial & Monograph Display (`bakeyzhang.dev`, `psd.bakeyzhang.dev`):** `Source Serif 4`, Georgia, `'Songti SC'`, `'Noto Serif SC'`, serif. Display scale `clamp(2.15rem, 4.2vw, 3.35rem)`, weight `600`, tracking `-0.025em`, `text-wrap: balance`, line-height `1.12`.
* **Developer Instrument Display (`mcpsifter.bakeyzhang.dev`):** `Schibsted Grotesk`, -apple-system, `'PingFang SC'`, `'Noto Sans SC'`, sans-serif. Display scale `clamp(2.05rem, 4vw, 3.2rem)`, weight `700`, tracking `-0.03em`, `text-wrap: balance`, line-height `1.08`.
* **Technical Reading Body (All 3 Sites):** `Source Sans 3`, -apple-system, `'PingFang SC'`, `'Hiragino Sans GB'`, `'Noto Sans SC'`, sans-serif. Base `1rem` (`16px`), measure `65–74ch`, line-height `1.65` (EN) / `1.78` (ZH).
* **Code, CLI, Hashes & Tabular Data Only:** `JetBrains Mono`, ui-monospace, SFMono-Regular, Menlo, monospace, with `font-variant-numeric: tabular-nums`. Never used as decorative small-caps chrome above headings.

### Strict Typographic Bans (Craft Floor)
1. **No kickers or eyebrows above headings** — every heading carries its own semantic weight.
2. **No all-caps tracked metadata labels** or dot-separated meta chrome (`A · B · C`).
3. **No decorative `01 / 02 / 03` section numbers** except when representing an actual causal pipeline order (e.g., Stage 0 → Stage 1 → Stage 1.5 → Runtime Guards).
4. **No single-word color/italic gimmick emphasis inside headlines**, no gradient text, and no trailing `→` arrows appended to links or button labels.

---

## 4. Component Stylings

* **Buttons:** Crisp, subtly rounded corners (`6px`). Primary actions fill with the surface's active accent (`--verdigris` on `mcpsifter.bakeyzhang.dev`, `--cobalt` on `bakeyzhang.dev` and `psd.bakeyzhang.dev`) with high-contrast text (`#FFFFFF` light / `#042523` or `#091936` dark). Minimum tap target `40px` block height; copy controls minimum `32×32px` (≥24px floor).
* **Structural Ledgers & Containers (No Card Walls):** Information is arranged as architectural specification rows, split asymmetric panels, and clean full-border sheets (`8px` radius, `1px solid var(--border)`). Never nest cards inside cards, never stamp identical icon-heading-paragraph tile grids, and never place one-sided vertical colored accent bars down the side of rounded boxes.
* **Depth & Elevation:** Predominantly flat drafting hierarchy distinguished by surface luminance and `1px` hairline borders. Diffused offset shadows (`0 8px 24px rgba(15, 23, 42, 0.07)` light / `0 12px 32px rgba(0, 0, 0, 0.42)` dark) appear strictly on elevated modal lightboxes, popovers, and interactive workbenches.
* **Data Tables (`@container` Responsive):** Semantic `<table>` inside a keyboard-scrollable `role="region" tabindex="0"` wrapper with `container-type: inline-size`, sticky `<thead>`, `tabular-nums`, and `@container (width < 620px)` clean stacked rows or controlled horizontal scroll where column alignment carries comparative meaning.
* **Interactive Tabs:** WAI-ARIA `role="tablist"` with `<button type="button" role="tab" aria-selected="...">`, border-drawn bottom underline indicator (`border-block-end: 2.5px solid`, WCAG 1.4.1 & forced-colors safe), `hidden="until-found"` panels with `beforematch` auto-activation, and inner wrappers carrying padding/borders so hidden panels leave zero empty strips.
* **Copy Controls:** Declarative Invoker Commands (`command="--copy" commandfor="<id>"`) with progressive `if (!('CommandEvent' in window))` click fallback, external `<span class="copy-tip" role="status">` live region, VoiceOver `\u00A0` repeat-announcement deduplication, and non-disabling icon+text confirmation.
* **Diagram Lightbox:** Native `<dialog closedby="any" aria-labelledby="...">` opened via `showModal()` with explicit visible Close button and `!('closedBy' in HTMLDialogElement.prototype)` Safari backdrop fallback.
* **Browser Surfaces:** Themed `::selection`, `caret-color`, `:focus-visible` (`2px solid` + `2px` offset), `text-underline-offset: 0.22em`, and subtle custom scrollbars (`scrollbar-color`).

---

## 5. Layout Principles & Motion

* **Container Width & Rhythm:** `max-width: 1120px` (`min(100% - 2rem, 1120px)`), generous section spacing (`clamp(3.25rem, 6vw, 5.25rem)` between major bands), always more vertical space above a heading than below it (`margin-block-start` ≥ `2.2×` `margin-block-end`).
* **Asymmetric First Viewports:** Lead immediately with the subject's concrete identity (`bakeyzhang.dev`: researcher overview + calm flat directory led by PSD 2.0; `mcpsifter.bakeyzhang.dev`: product thesis + working 4-scenario request lifecycle inspector + 1-click install), never a generic centered hero over 4 metric boxes.
* **Bilingual EN / 中文 Support:** Persistent two-state language switch (`data-lang="en" | "zh"`) applied FOUC-free in `<head>` and synced across `localStorage`, with balanced CJK line-height (`1.78`) and natural idiomatic copy on both languages (never stiff word-for-word machine translation).
* **Two-State Color Scheme Control:** Follows system preference (`light dark`) by default; toggling stores only the explicit divergence override (`light` or `dark`) and removes `localStorage` entry when returning to match OS preference, listening to `window` `storage` events across tabs.
* **Restrained Motion:** Zero scattered scroll-reveal fade-ups on every section. Motion responds strictly to direct user interaction (scenario trace switching, tab transitions, copy confirmation, lightbox open) with exponential ease-out (`cubic-bezier(0.22, 1, 0.36, 1)`) and full `prefers-reduced-motion: reduce` respect.
