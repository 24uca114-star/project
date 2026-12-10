---
name: "Super.money Fintech Design System"
description: "High-contrast vibrant yellow, ink black, and clean white fintech design system for a UPI payment and cashback mobile app."
---

## Overview

Super.money is a high-energy, modern Indian UPI payments and cashback rewards mobile experience built for young, digitally native consumers. The interface pairs an unapologetically vibrant electric yellow primary accent with crisp ink-black focal cards and clean white/light-grey surfaces. Typography is bold and geometric for balances and headlines, paired with a clean neo-grotesque body face for instant scannability. The design follows Material Design 3 principles adapted for modern fintech: generous rounded-rectangular cards, subtle borders, soft elevation, and clear visual hierarchy without clutter.

## Colors

The palette anchors on **Super Yellow** (`#FFD600`) for primary actions, cashback highlights, and brand energy, paired with **Ink Black** (`#111111`) for high-contrast hero cards, primary CTAs, and active navigation states, set over a clean **Light Grey** (`#F6F6F8`) canvas and **Pure White** (`#FFFFFF`) card surfaces.

- **Primary (`primary`):** Super Yellow (`#FFD600`) with deep ink text (`#111111`) for maximum legibility and punchy fintech energy.
- **Secondary (`ink`):** Ink Black (`#111111`) with crisp white text (`#FFFFFF`) for premium dark cards (Cashback Wallet, QR Scanner controls, Primary Action pills).
- **Surfaces:** Clean white (`#FFFFFF`) cards on a subtle neutral grey (`#F6F6F8`) background, with soft muted containers (`#EFEFF3`) for quick-action tiles and input fields.
- **Status:** Semantic green (`#15803D`), amber (`#B45309`), and red (`#B91C1C`) are reserved strictly for payment success, pending states, and failed transactions.

```yaml
colors:
  primary: "#FFD600"
  on-primary: "#111111"
  primary-soft: "#FFF5B8"
  on-primary-soft: "#3A3000"
  ink: "#111111"
  on-ink: "#FFFFFF"
  ink-muted: "#262629"
  on-ink-muted: "#F4F4F6"
  background: "#F6F6F8"
  on-background: "#111111"
  surface: "#FFFFFF"
  on-surface: "#111111"
  surface-container-low: "#FAFAFC"
  surface-container: "#EFEFF3"
  surface-container-high: "#E4E4EA"
  on-surface-variant: "#5C5C66"
  outline: "#8E8E98"
  outline-variant: "#E2E2E8"
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  error: "#B91C1C"
  on-error: "#FFFFFF"
  error-container: "#FEE2E2"
  on-error-container: "#7F1D1D"
```

## Typography

This design system uses a high-contrast geometric and neo-grotesque pairing: **Wix Madefor Display** for bold headlines, rupee balances, and key metrics, **Instrument Sans** for crisp UI labels, transaction rows, and body copy, and **Source Code Pro** for UPI IDs, reference numbers, and card digits. All currency figures, timestamps, and percentages use `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 36px
    fontWeight: 800
    lineHeight: 42px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 30px
    fontWeight: 800
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Wix Madefor Display"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 17px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: -0.15px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: -0.1px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.25px
  mono-sm:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first single-column fluid layout sized for 390px viewports, with 16px horizontal page margins, 12px–16px card gaps, and an 80px bottom clearance above the fixed 4-tab bottom navigation bar. Built on a strict 4px/8px grid.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 24px
  page-margin: 16px
```

## Elevation & Depth

Hierarchy is achieved through **clean tonal contrast and hairline borders** rather than heavy drop shadows. White cards (`surface`) sit on the light-grey canvas (`background`) with a crisp `1px` border (`outline-variant`) and subtle `shadow-sm` only on floating elements such as the fixed bottom navigation bar, primary FABs, and modal sheets.

## Shapes

Generous, friendly rounded-rectangular geometry following Material Design 3: `16px` (`lg`) for standard cards, `20px` (`xl`) for hero cashback and balance cards, `12px` (`md`) for quick-action icon tiles and input fields, and `9999px` (`full`) for pills, avatars, and primary CTA buttons.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 20px
  2xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Snappy, tactile fintech responsiveness. Button presses and tab switches respond in 120ms; bottom sheets and payment state transitions decelerate smoothly over 240ms.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Energetic, clear, trustworthy, and Indian-fintech-native (e.g., "Instant UPI, real cashback", "Scan any QR", "Money sent to Aarav"). Avoid jargon or robotic banking phrasing.
- **Capitalisation:** Sentence case for headings, buttons, and list items; uppercase only for tiny category tags if needed.
- **Numbers & Currency:** Always use Indian Rupee (`₹`) with Indian numbering commas (`₹1,24,500`, `₹42.50`) and `tabular-nums`.
- **Action Labels:** Use direct verb-object labels (`Pay ₹850`, `Check Balance`, `Scratch Now`, `Add Bank Account`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **List** → `@components/list.html` — `list-single`, `list-two-line`, `list-leading-icon`, `list-trailing-action`, `list-interactive`, `list-interactive-2`
