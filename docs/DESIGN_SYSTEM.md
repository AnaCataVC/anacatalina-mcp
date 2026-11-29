# Ana-Catalina Design System

This document defines the aesthetics, visual identity, color palette, and design guidelines shared across Ana-Catalina's web ecosystem (`anacatalina-homepage`, `anacatalina-cv`, `projects-hub`, and `anacatalina-mcp`).

The primary goal is to maintain absolute visual consistency based on minimalism, generous negative space, geometric typography, and a refined use of harmonic pastel-tech tones.

---

## 1. Visual Identity & Brand Emblem

The brand identity is anchored by the 3D fluid glass **AC Monogram**:
- **Geometry**: An interconnected, continuous tubular 3D monogram intertwining the letterforms **'A'** (vertical arch in luminous violet) and **'C'** (horizontal torus in crystal aqua) with optical refraction, smooth specular rim highlights, and spherical rounded cap terminations.
- **Canonical Assets**:
  - `logo-ac.png`: 512×512 high-resolution transparent raster asset optimized for modern displays.
  - `favicon.svg` & `icon.svg`: Native resolution-independent SVG wrappers with embedded high-DPI base64 imagery.
  - `favicon.ico`: Standard multi-resolution ICO fallback.
  - Webmanifest & Touch icons: `favicon-32x32.png`, `favicon-96x96.png`, `apple-touch-icon.png` (180×180), `icon-192.png`, `icon-512.png`.

---

## 2. Color Palette (Pastel-Tech System)

The palette balances technical precision with friendly, desaturated warmth. Configured as native CSS theme variables in Tailwind CSS v4 (`src/styles/global.css` / `src/styles.css`) or CSS custom properties (`anacatalina-mcp/templates/index.html`).

### 2.1 Brand Tokens (Core Palette)

| Token / Class | Name | Hex Code | Semantic Role |
| :--- | :--- | :--- | :--- |
| `--color-brand-violet`<br/>`text-brand-violet`, `bg-brand-violet` | **Electric Violet** | `#8B5CF6` | Primary brand accent, 'A' loop color, primary action button |
| `--color-brand-violet-light`<br/>`text-brand-violet-light` | **Luminous Lavender** | `#C49BFF` | High-contrast text, focus rings & glowing states in Dark Mode (WCAG AAA) |
| `--color-brand-violet-deep` | **Deep Violet** | `#6D28D9` | Button gradient depth, volumetric shading |
| `--color-brand-aqua`<br/>`text-brand-aqua`, `bg-brand-aqua` | **Crystal Aqua** | `#2EE6E5` | Secondary brand accent, 'C' torus color, secondary button border & hover |
| `--color-brand-aqua-light` | **Glacial Aqua** | `#A5F3FC` | Ambient reflections, specular ring shine |
| `--color-brand-aqua-deep` | **Deep Cyan** | `#0891B2` | Shading of curved torus surfaces, light-mode aqua contrast |

### 2.2 Pastel Support Tokens

| Token / Class | Name | Hex Code | Usage |
| :--- | :--- | :--- | :--- |
| `--color-pastel-lilac` | **Pastel Lilac** | `#CDB4F6` | Subtle tags, badge borders, hover tints |
| `--color-pastel-pink` | **Pastel Pink** | `#FBCFE8` | Soft decorative accents, secondary highlights |
| `--color-pastel-cyan` | **Pastel Cyan** | `#B2EFF7` | Code callouts, subtle pill active borders |
| `--color-pastel-blue` | **Pastel Blue** | `#BCDFFB` | Informational graphics, links, charts |
| `--color-pastel-mint` | **Pastel Mint** | `#C8F3E0` | Success states, active availability badges |

### 2.3 Surface & Canvas Tokens

- **Light Canvas**: `bg-slate-50` (`#F8FAFC`), surfaces in pure white `bg-white` (`#FFFFFF`).
- **Dark Canvas**: `bg-slate-900` (`#0F172A`), container surfaces in `bg-slate-800` (`#1E293B`).
- **Text Primary**: `text-slate-800` (Light) / `text-white` or `text-slate-100` (Dark) — *Strictly avoiding pure `#000000`*.
- **Text Secondary**: `text-slate-600` (Light) / `text-slate-400` (Dark).

---

## 3. Avatar & Portrait Presentation

- **Homepage (`Portrait.astro`)**: Uses a pure vector **knockout mask** filled in `text-brand-violet dark:text-brand-violet-light` (matching the "Ana-Catalina" headline) with illustration line-art cut out to 100% transparency against the canvas background. Sits directly on the canvas with no outer ring (`hover:scale-[1.03]`), preserving negative space.
- **CV (`src/pages/index.astro`)**: Displays the photographic portrait (`foto-perfil.jpg`) inside a clean glass-framed rounded-square card (`bg-white/90 dark:bg-slate-800/90 p-2 rounded-[20px] ring-1 ring-slate-200/80 dark:ring-white/10 shadow-lg`) with concentric inner rounding (`rounded-[12px]`, respecting $R_{\text{inner}} = R_{\text{outer}} - W$).

---

## 4. Button & Interactive Component Patterns

### 4.1 Primary Action Button (CV / Primary CTA)
- **Gradient & Glass Edge**: `bg-gradient-to-r from-violet-600 to-brand-violet hover:from-violet-500 hover:to-brand-violet-light ring-1 ring-inset ring-white/20`
- **Glow Shadow**: `shadow-sm hover:shadow-[0_0_22px_rgba(139,92,246,0.45)]`
- **Shape & Elevation**: `rounded-2xl`, `hover:-translate-y-0.5 active:translate-y-0 active:scale-[0.98]`, with animated directional arrow (`group-hover:translate-x-0.5`)
- **Typography**: Semibold white text, tracking-wide.

### 4.2 Secondary Action Button (Projects / Secondary CTA)
- **Base & Glass Edge**: `bg-white dark:bg-slate-800/90 border border-brand-aqua/40 dark:border-brand-aqua/50 dark:ring-1 dark:ring-inset dark:ring-white/5`
- **Interactive Hover**: `hover:border-brand-aqua dark:hover:border-brand-aqua hover:bg-brand-aqua/5 dark:hover:bg-brand-aqua/10 text-slate-800 dark:text-slate-100 hover:text-brand-aqua-deep dark:hover:text-brand-aqua hover:shadow-[0_0_20px_rgba(46,230,229,0.3)]`
- **Shape & Elevation**: `rounded-2xl`, `hover:-translate-y-0.5 active:translate-y-0 active:scale-[0.98]`, with animated directional arrow (`group-hover:translate-x-0.5`)

### 4.3 Circular Social Icon Buttons (56×56px)
- **Dimensions**: `w-14 h-14 rounded-full`
- **Base**: `bg-slate-50/80 dark:bg-slate-800/80 border border-slate-200 dark:border-slate-700`
- **Interactive Hover**: `hover:bg-brand-aqua/10 dark:hover:bg-slate-700 hover:text-brand-aqua dark:hover:text-brand-aqua hover:border-brand-aqua/50 dark:hover:border-brand-aqua/50 hover:shadow-[0_0_15px_rgba(46,230,229,0.2)] hover:-translate-y-1 active:translate-y-0 active:scale-95`

---

## 5. Typography

- **Headlines & Display:** `font-sans` (`Outfit`) — Clean, geometric curves with open apertures (`300`, `400`, `500`, `600`, `700`).
- **Body & Paragraphs:** `Inter` — Optimal legibility in technical copy and descriptions (`400`, `500`).
- **Code & Specs:** `JetBrains Mono` / `font-mono` — Monospaced technical elements.
- **Hero Title Accent**: "Ana-Catalina" styled in `text-brand-violet dark:text-brand-violet-light` (Electric Violet); terminal period styled in `text-brand-aqua` with `hover:drop-shadow-[0_0_8px_rgba(46,230,229,0.8)]`.

---

## 6. Decorative Background, Theme Policy & Ecosystem Navigation

- **Vector line-art botanical poppy flower (`PoppyBackground`)**:
  - Rendered via CSS `mask-image: url('/poppy-bg.svg')` (or `/poppy.svg` in `anacatalina-mcp`) to keep the HTML lightweight and HTTP-cacheable while adapting dynamically to theme colors (`bg-indigo-900 dark:bg-indigo-100`).
  - Positioned fixed: `fixed -bottom-10 -right-10 w-[600px] h-[600px] lg:w-[800px] lg:h-[800px]`.
  - Subtle opacity: `opacity-[0.04] dark:opacity-[0.06] pointer-events-none -z-10`.
- **Theme Policy per Site**:
  - `anacatalina-homepage`: Intentionally locks `class="dark"` on `<html>` with no local theme switcher; light-mode utility classes remain as a token parity layer.
  - `anacatalina-mcp`: Defaults to `dark` with a local theme switcher persisted in `localStorage.theme`.
  - `anacatalina-cv` & `projects-hub`: Follow OS `prefers-color-scheme` when `localStorage.theme` is unset, with a local theme switcher persisted in `localStorage.theme`.
- **Ecosystem Navigation**:
  - Navigate between `*.ana-catalina.com` siblings in the **same tab**; reserve `target="_blank" rel="noopener noreferrer"` strictly for external sites (LinkedIn, GitHub, DOIs, etc.).
