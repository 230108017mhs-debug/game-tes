---
name: "Garis Depan — Tactical UI Design System"
description: "Gritty mid-2000s military tactical shooter UI system with dark gunmetal chamfered panels, amber primary actions, olive accents, stencil headings, and condensed tactical sans."
---

## Overview

**Garis Depan** is an offline third-person tactical military shooter for mobile in landscape (16:9) orientation with Indonesian interface copy. The UI evokes mid-2000s console war games: dark gunmetal surfaces, angled cut corners (chamfered plates), thin tactical borders, subtle film grain, and high-contrast amber (`#F2A624`) callouts over deep olive-charcoal (`#0E1110` / `#1A201D`).

- **Tone & Mood:** Gritty, disciplined, high-contrast, field-tested military hardware.
- **Target Device:** Landscape 16:9 mobile viewport (`1600x900` canvas frame) with minimum `48px` touch targets on all interactive controls.
- **Iconography:** Simple, solid military-style icons via Material Symbols Outlined (filled weight) or crisp inline geometric SVG crosshairs and rank insignias.

## Colors

The palette preserves the exact tactical colors specified for Garis Depan: deep charcoal-olive ground (`#0E1110`), gunmetal panels (`#1A201D`), tactical olive (`#5C6B3A`), amber primary actions (`#F2A624`), danger red (`#C93F2E`), health green (`#6FBF73`), and warm off-white text (`#EDEAE0`).

- **Primary (`#F2A624`):** Tactical amber for primary actions (`MULAI MISI`, `PAKAI`, `BERANGKAT`), active tabs, and selection highlights. Paired with `#1A1200` foreground text.
- **Secondary (`#5C6B3A`):** Military olive drab for secondary tactical badges, rank bars, and owned/equipped indicators.
- **Surfaces (`#0E1110` / `#1A201D`):** Matte gunmetal background and panel layers with `#EDEAE0` warm bone-white primary text and `#B4B1A6` secondary labels.
- **Semantic (`#6FBF73` / `#C93F2E`):** Health green for HP, armor, and positive stat deltas; danger red for low HP, locked warnings, and destructive actions.

```yaml
colors:
  primary: "#F2A624"
  on-primary: "#1A1200"
  primary-container: "#3D2905"
  on-primary-container: "#FFDDB3"
  secondary: "#5C6B3A"
  on-secondary: "#EDEAE0"
  secondary-container: "#283509"
  on-secondary-container: "#D8EAAD"
  surface: "#0E1110"
  surface-container-low: "#141816"
  surface-container: "#1A201D"
  surface-container-high: "#232B27"
  surface-container-highest: "#2E3833"
  on-surface: "#EDEAE0"
  on-surface-variant: "#B4B1A6"
  outline: "#3E4A43"
  outline-variant: "#28302B"
  health: "#6FBF73"
  on-health: "#0B1A0C"
  danger: "#C93F2E"
  on-danger: "#FFFFFF"
  scrim: "#070908"
```

## Typography

**Black Ops One** provides bold, military stencil headings for screen titles, ranks, and primary action callouts. **Barlow Condensed** handles all body copy, stat labels, weapon descriptions, and tabular numbers (`tabular-nums`) for crisp legibility in dense 16:9 landscape HUDs and menus.

```yaml
typography:
  display-lg:
    fontFamily: "Black Ops One"
    fontSize: 48px
    fontWeight: 400
    lineHeight: 52px
    letterSpacing: 1.5px
  display-lg-mobile:
    fontFamily: "Black Ops One"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 36px
    letterSpacing: 1px
  headline-lg:
    fontFamily: "Black Ops One"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 36px
    letterSpacing: 1px
  headline-md:
    fontFamily: "Black Ops One"
    fontSize: 22px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0.8px
  title-lg:
    fontFamily: "Barlow Condensed"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: 0.5px
  title-md:
    fontFamily: "Barlow Condensed"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 22px
    letterSpacing: 0.4px
  body-lg:
    fontFamily: "Barlow Condensed"
    fontSize: 17px
    fontWeight: 500
    lineHeight: 22px
    letterSpacing: 0.2px
  body-md:
    fontFamily: "Barlow Condensed"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.2px
  label-lg:
    fontFamily: "Barlow Condensed"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.8px
  label-md:
    fontFamily: "Barlow Condensed"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.6px
  label-sm:
    fontFamily: "Barlow Condensed"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.8px
```

## Layout & Spacing

Screens target a **16:9 Landscape** mobile layout (`1600x900`) with a consistent outer safe-area margin (`24px`), fixed top tactical header (`64px`), and bottom navigation dock (`64px`) on lobby/menu screens. Every interactive button, tab, and HUD control meets a minimum `48px` touch target height.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 24px
```

## Elevation & Depth

Depth is achieved through matte gunmetal surface stepping (`#0E1110` -> `#1A201D` -> `#232B27`), `1px` crisp tactical borders (`#3E4A43`), subtle top-edge specular highlights, and dark ambient drop shadows. Overlays and HUD panels over 3D/artwork backgrounds use dark semi-opaque gunmetal (`bg-surface-container/90`) without heavy blur so text stays razor sharp.

## Shapes

UI panels, cards, and buttons use **angled cut corners (chamfered plates)** via `clip-path: polygon(...)` alongside crisp `2px` (`rounded-sm`) or `0px` (`rounded-none`) technical edges. Circular geometry (`rounded-full`) is reserved for HUD joysticks, radial reticles, and status indicators.

```yaml
rounded:
  none: 0px
  sm: 2px
  DEFAULT: 4px
  md: 6px
  lg: 8px
  full: 9999px
```

## Motion & Micro-interaction

Interactions snap like mechanical weapon switches: fast `100ms` state transitions on button press and tab switches, `180ms` panel reveals, and zero bouncy or decorative looping animations.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 120ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

All interface text is written in **Bahasa Indonesia** using concise, authoritative military terminology:
- **Action Labels:** Imperative Indonesian verbs in uppercase (`MULAI MISI`, `PAKAI`, `BELI`, `TINGKATKAN`, `BERANGKAT`, `KEMBALI`, `ISI PELURU`).
- **Terminology:** Consistent terms across all screens (`Beranda`, `Senjata`, `Perlengkapan`, `Garasi`, `Misi`, `Pengaturan`, `Mode Offline`, `Koin`, `Medali`).
- **Numbers:** Tabular numerals (`tabular-nums`) for all ammo counts, XP, currency, and stat percentages.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
