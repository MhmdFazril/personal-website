---
name: "Fazril — Asymmetric Editorial Portfolio"
description: "Exclusive dark-mode editorial & neo-brutalist design system for Mhmd Fazril's creative developer portfolio, pairing oversized Space Grotesk typography with Electric Lime (#D0FF32) high-contrast accents."
---

## Overview

This design system powers an **Asymmetric Editorial Developer Portfolio** for **Mhmd Fazril**, a Web Developer focused on web applications, business management systems, enterprise applications, and SaaS products.

The aesthetic blends **Creative Editorial & Motion Design (35%)**, **Modern Neo-Brutalism (25%)**, **Futuristic Developer Aesthetic (20%)**, **Asymmetric Bento Grid (15%)**, and **Premium SaaS Design (5%)**. The visual language relies on controlled asymmetry, oversized poster-like typography, sharp corners, hairline structural borders, monochromatic photography, and deliberate negative space.

### Do's and Don'ts
- **Do** use exclusive dark mode (`#101010` primary canvas, `#181818` secondary bands, `#202020` elevated surfaces).
- **Do** use Electric Lime (`#D0FF32`) selectively for high-contrast focal points (featured hero word, identification strip, marquee band, Laravel featured Bento block, Contact section takeover, and active states).
- **Do** pair sharp corners (`0px`–`2px`) with `1px` structural borders (`#383838`) and generous negative space.
- **Don't** use rounded cards, glassmorphism (`backdrop-blur`), neon glow blobs, purple-blue gradients, or repetitive equal-sized card grids.
- **Don't** display fake statistics, skill percentages, progress bars, or circular charts.

## Colors

The palette is anchored in deep obsidian neutrals (`#101010`, `#181818`, `#202020`) and warm off-white (`#F3F3EE`), punctuated by high-voltage **Electric Lime** (`#D0FF32`) with `#101010` ink for maximum legibility.

- **Primary (`#D0FF32`):** Electric Lime accent for high-contrast focal moments and full-bleed editorial bands.
- **Surface (`#101010`):** Main obsidian canvas background.
- **Surface Secondary (`#181818`):** Secondary section background for tonal separation without borders.
- **Surface Elevated (`#202020`):** Elevated surface for interactive blocks, Bento cells, and expanded accordion panels.
- **Exhibit Backgrounds:** Muted, low-saturation dark backdrops (`exhibit-olive`, `exhibit-slate`, `exhibit-plum`, `exhibit-earth`) for framing featured project previews.

```yaml
colors:
  primary: "#D0FF32"
  on-primary: "#101010"
  surface: "#101010"
  on-surface: "#F3F3EE"
  surface-secondary: "#181818"
  on-surface-secondary: "#F3F3EE"
  surface-elevated: "#202020"
  on-surface-elevated: "#F3F3EE"
  on-surface-muted: "#A1A1A1"
  outline: "#383838"
  outline-subtle: "#262626"
  exhibit-olive: "#23261C"
  exhibit-slate: "#1A222B"
  exhibit-plum: "#231C2B"
  exhibit-earth: "#29211B"
  error: "#FF5449"
  on-error: "#101010"
```

## Typography

Typography acts as the primary architectural element. **Space Grotesk** (700/800) drives poster-scale headlines with tight tracking and compact line heights. **Plus Jakarta Sans** handles readable editorial copy in Indonesian and English. **JetBrains Mono** anchors technical annotations, numbered section labels (`01 / ...`), timestamps, and metadata.

Every display and headline level above `32px` includes a dedicated `-mobile` token (`<= 32px` or scaled cleanly for `390px` viewports) so mobile compositions stay bold without horizontal overflow.

```yaml
typography:
  display-poster:
    fontFamily: "Space Grotesk"
    fontSize: 136px
    fontWeight: 800
    lineHeight: 0.92
    letterSpacing: -0.04em
  display-poster-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 52px
    fontWeight: 800
    lineHeight: 0.94
    letterSpacing: -0.035em
  display-xl:
    fontFamily: "Space Grotesk"
    fontSize: 104px
    fontWeight: 800
    lineHeight: 0.95
    letterSpacing: -0.035em
  display-xl-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 44px
    fontWeight: 800
    lineHeight: 0.98
    letterSpacing: -0.03em
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 80px
    fontWeight: 800
    lineHeight: 0.98
    letterSpacing: -0.03em
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 36px
    fontWeight: 800
    lineHeight: 1.02
    letterSpacing: -0.025em
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 1.05
    letterSpacing: -0.025em
  headline-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: -0.02em
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: -0.02em
  headline-sm:
    fontFamily: "Space Grotesk"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: -0.015em
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: -0.01em
  body-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: 0em
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: 0em
  body-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: 0.005em
  label-lg:
    fontFamily: "JetBrains Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.06em
  label-md:
    fontFamily: "JetBrains Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.08em
  label-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0.1em
```

## Layout & Spacing

A **12-column asymmetric editorial grid** built around a `1440px` desktop canvas with `64px–80px` horizontal margins, collapsing to an **8-column** layout on tablet (`768px`) and a **4-column** editorial stack on mobile (`390px`). Selected display typography, marquees, and staggered imagery intentionally bleed or offset across grid tracks.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  gutter-2xl: 48px
  section-sm: 64px
  section-md: 96px
  section-lg: 144px
  page-margin: 64px
  page-margin-mobile: 20px
```

## Elevation & Depth

Hierarchy is established through **tonal surface stepping** (`#101010` → `#181818` → `#202020`), **high-contrast typographic scale**, and **crisp 1px hairline borders** (`#383838`). Drop shadows and backdrop blurs are intentionally avoided to preserve the flat, Swiss-editorial and Neo-Brutalist character.

## Shapes

Sharp, architectural corners (`0px` default) define all containers, buttons, project frames, and Bento blocks. Only tiny indicator dots or stickers may use full circular geometry when explicitly called for.

```yaml
rounded:
  none: 0px
  DEFAULT: 0px
  xs: 2px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, mechanical, and purposeful. Hover states respond within `180ms` using `transform` and `opacity` only—animating diagonal arrows, subtle image zoom/displacement, and high-contrast color inversions. All animations respect `prefers-reduced-motion: reduce`.

```yaml
motion:
  state-change:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  image-zoom:
    duration: 450ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  panel-expand:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
```

## Voice & Content Strategy

- **Bilingual Editorial Voice:** Expressive headlines, navigation labels, project categories, and technical annotations are written in **English** (`BUILDING BEYOND CODE.`, `01 / THE HUMAN BEHIND THE SCREEN`). Personal storytelling, biography, and conversational invitations are written in **Indonesian** (`Saya membangun aplikasi web...`, `Punya ide, project, atau ingin berkolaborasi?`).
- **Action Labels:** Direct, verb-led or editorial (`Explore My Work`, `Get in Touch`, `View Case Study ↗`, `SAY HELLO ↗`, `Download CV`).
- **Integrity:** Never invent client metrics, dates, or fake project URLs; clearly mark placeholders where real assets or details will be supplied.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
