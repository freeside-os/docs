---
layout: default
title: Visual Identity Guide
parent: Reference
nav_order: 3
description: Brand mark, color palette, typography, and web styling tokens shared across Freeside OS web properties.
---

# Visual Identity Guide

This guide defines the visual language shared across the Freeside OS web ecosystem — primarily the landing site (`freeside-os.github.io`) and the technical documentation portal (`freeside-os.github.io/docs`).

## Brand Mark — Sliced Monolith Spindle

The Freeside OS mark is a geometric **O'Neill spindle** rendered as four tapered diagonal bars. It combines two core references:

* **Neuromancer heritage:** Freeside is a rotating cigar-shaped orbital habitat (O'Neill spindle), with Villa Straylight at its narrow tip.
* **System architecture:** Parallel, discrete slices representing Freeside's immutable read-only `/usr`, `/etc` OverlayFS, and atomic Btrfs generations.

<p style="display:flex; flex-wrap:wrap; align-items:center; gap:20px; padding:20px; background:#0c101b; border:1px solid #1f293d; border-radius:8px; width:fit-content;">
  <img src="{{ '/assets/logo.svg' | relative_url }}" alt="Freeside OS Sliced Monolith Spindle logo" width="64" height="64" />
  <img src="{{ '/assets/org-avatar.png' | relative_url }}" alt="Freeside OS GitHub organization avatar" width="64" height="64" style="border-radius:12px; border:1px solid #1f293d;" />
  <img src="{{ '/assets/favicon.svg' | relative_url }}" alt="Freeside OS favicon badge" width="48" height="48" />
  <img src="{{ '/assets/favicon-32x32.png' | relative_url }}" alt="Freeside OS 32px favicon" width="32" height="32" />
</p>

### Asset Inventory

| Asset | Dimensions | Location | Usage |
| --- | --- | --- | --- |
| `logo.svg` | `64×64` viewBox | `docs/assets/` & `website/assets/` | Primary vector mark for headers, footers, READMEs, and lockups. |
| `org-avatar.png` (`org-avatar.svg`) | `512×512` px | `docs/assets/` | GitHub organization profile image & social avatars (full-bleed `#090c14` with ambient radial glow and ~22% safe margin for square or circle crops). |
| `favicon.svg` | `64×64` viewBox | `docs/assets/` & `website/assets/` | Browser tab SVG favicon (includes `#090c14` rounded badge + `#1f293d` border for legibility on both light and dark browser chrome). |
| `favicon-32x32.png` | `32×32` px | `docs/assets/` & `website/assets/` | PNG favicon fallback. |
| `apple-touch-icon.png` | `180×180` px | `docs/assets/` & `website/assets/` | iOS / mobile home-screen bookmark icon. |
| `og-card.png` (`og-card.svg`) | `1200×630` px | `website/assets/` | Open Graph / social preview card. |

### Usage Rules

* **Clear space:** Maintain at least `25%` of the mark's width as clear space on all sides.
* **Minimum size:** Do not render `logo.svg` smaller than `16×16` px. Use `favicon.svg` (with its dark rounded container) whenever the mark sits on a light or unpredictable background.
* **Color fidelity:** Always preserve the cyan (`#47e5ff`) → violet (`#9b72ff`) → magenta (`#f042d4`) gradient direction from bottom-left to top-right. Do not rotate, stretch, or recolor individual slices.

---

## Color Palette

Freeside uses a **deep space navy** dark canvas paired with restrained **cyan-to-magenta** neon accents.

### Surfaces & Borders

| Token | Hex | Role |
| --- | --- | --- |
| `--bg` | `#090c14` | Primary page canvas |
| `--bg-elevated` / Sidebar | `#0d1220` | Sidebar navigation, terminal header bars |
| `--surface` | `#101522` | Cards, callouts, search input, tables |
| `--surface-alt` | `#0c101b` | Code blocks, terminal bodies |
| `--surface-hover` | `#141b2c` | Hover states, table headers, active sidebar row |
| `--border-subtle` | `#182032` | Section dividers, table row hairlines |
| `--border` | `#1f293d` | Card borders, code containers, sidebar border |
| `--border-strong` | `#2c3a56` | Badges, secondary buttons, focused hover borders |

### Typography & Ink

| Token | Hex | Role |
| --- | --- | --- |
| `--text-strong` | `#f5f8ff` | Headings, active labels, emphasized values |
| `--text` | `#e8ecf4` | Primary body copy |
| `--text-muted` | `#98a6bd` | Secondary descriptions, metadata, inactive tabs |
| `--code-text` | `#d6e2f5` | Preformatted code & terminal output |

### Brand & Semantic Accents

| Token | Hex | Role |
| --- | --- | --- |
| `--cyan` | `#47e5ff` | Primary links, focus rings, active tab indicators, live status |
| `--violet` | `#9b72ff` | Gradient midpoint, `NOTE` callouts |
| `--magenta` | `#e86ed4` | Active sidebar accent bar, `IMPORTANT` callouts, planned badges |
| `--magenta-bright` | `#f042d4` | Gradient endpoint, brand hairline highlights |
| `--green` | `#4ade80` | Success indicators (`✓`, added packages), `TIP` callouts |
| `--yellow` | `#fbbf24` | Modified packages (`~`), transitions, `WARNING` callouts |
| `CAUTION` / Error Red | `#f87171` | Destructive / error states, `CAUTION` callouts (`docs/_sass/custom/custom.scss`) |

### Brand Gradient

```css
background: linear-gradient(90deg, #47e5ff 0%, #9b72ff 52%, #f042d4 100%);
```

Use sparingly for:
* The `2px` top hairline accent bar on headers and H1 underlines.
* Hero headline emphasis and primary CTA buttons.

---

## Typography

| Role | Font Family | Fallback Stack | Weights |
| --- | --- | --- | --- |
| **UI & Prose** | `Inter` | `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif` *(landing site also lists `Oxygen, Ubuntu, Cantarell`)* | `400`, `500`, `600`, `700` |
| **Code & Technical Labels** | `JetBrains Mono` | `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace` | `400`, `500`, `600` |

* Load fonts with `display=swap` so text renders immediately with system fonts and upgrades without layout shift.
* Use `JetBrains Mono` for CLI commands, paths (`/usr`, `/etc`), component names (`straylight`, `rig`), badges, and section kickers (`01 // SYSTEM MODEL`).

---

## Cross-Site Consistency (`/` vs. `/docs`)

* **Landing site (`freeside-os.github.io`):** Tokens live in `website/styles.css` under `:root`.
* **Docs portal (`freeside-os.github.io/docs`):** Matching SCSS tokens live in `docs/_sass/color_schemes/wintermute.scss`, `docs/_sass/custom/setup.scss`, and `docs/_sass/custom/custom.scss`.
* Both sites share the same S2 favicon set and link directly to each other (`Docs ↗` on the landing site; `← Freeside OS` in the docs header).
