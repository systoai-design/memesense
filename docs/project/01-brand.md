---
type: brand
client: Systo
project: memesense
date: 2026-07-05
status: approved
---

# Brand — memesense (snapshot of shipped reality)

> Extracted 2026-07-05 from `app/globals.css` ("MemeSense - Premium UI Design System / Stem Design") and `app/layout.js` font loading. This is what is live in code.

## Look & tone
Premium dark "degen terminal": OLED-black backgrounds, a single loud neon-green accent, glassmorphism cards (blur 16px, translucent borders), subtle 3D hover tilts. Dark theme is enforced — `[data-theme="light"]` is intentionally mapped to the dark palette. Voice (README/metadata): confident, trader-facing, emoji-friendly ("spot gems", "AI-powered").

## Palette (from app/globals.css)
| Role | Token | Value |
|---|---|---|
| Primary accent (neon green) | `--primary` | `#CCFF00` |
| Primary dim | `--primary-dim` | `#A3CC00` |
| Primary glow | `--primary-glow` | `rgba(204,255,0,0.4)` |
| Success | `--success` | `#00D47E` |
| Warning | `--warning` | `#FFB800` |
| Danger | `--danger` | `#FF4D6D` |
| Background (base) | `--bg-primary` | `#050505` |
| Background (raised) | `--bg-secondary` / `--bg-tertiary` | `#0A0A0A` / `#111111` |
| Card / glass | `--bg-card` / `--glass-bg` | `rgba(18,18,18,0.7)` / `rgba(10,10,10,0.6)` |
| Text | `--text-primary` / `-secondary` / `-muted` | `#FFFFFF` / `rgba(255,255,255,0.7)` / `rgba(255,255,255,0.4)` |
| Border | `--border` / `--border-light` | `rgba(255,255,255,0.08)` / `rgba(255,255,255,0.12)` |
| Border glow | `--border-glow` | `rgba(204,255,0,0.3)` |
| Gradient (primary) | `--gradient-primary` | `linear-gradient(135deg, #CCFF00 0%, #D4FF33 100%)` |
| Gradient (text) | `--gradient-text` | `linear-gradient(90deg, #FFFFFF 0%, #CCFF00 100%)` |

## Typography (next/font/google in app/layout.js)
- **Headings:** Space Grotesk → `--font-heading` (h1–h4, hero/section titles, pricing amounts)
- **Body/UI:** Inter → `--font-sans` (fallback -apple-system, Segoe UI)
- **Numeric/mono:** JetBrains Mono → `--font-mono` (fallback SF Mono)

## Shape & motion
- Radii: 8 / 16 / 24 / 32 px (`--radius-sm/md/lg/xl`), pill `9999px`
- Glass: `backdrop-filter: blur(16px)`, 1px translucent border, `.glass-card` hover lifts -4px (optional `.glass-card-3d` rotateX/Y tilt)
- Transitions: 0.15s / 0.3s / 0.5s `cubic-bezier(0.4, 0, 0.2, 1)`
- Shadows deliberately removed (`--shadow-*: none`) — glow/borders carry depth

## Brand rules (enforceable)
1. Accent is `#CCFF00` neon green ONLY — never substitute a generic green; dim state is `#A3CC00`.
2. Backgrounds stay OLED-black (`#050505`/`#0A0A0A`/`#111111`); no light theme — dark is enforced globally.
3. Status colors fixed: success `#00D47E`, warning `#FFB800`, danger `#FF4D6D` (up/down PnL must use these).
4. Fonts: Space Grotesk for headings, Inter for body, JetBrains Mono for numbers/addresses — loaded via next/font, no new font imports.
5. Cards use the glass recipe (translucent bg + blur 16px + `rgba(255,255,255,0.08)` border + radius 16–24px); no hard drop shadows.
6. All new styles must consume the CSS variables in `app/globals.css` — no hardcoded hex in components.
