---
name: Havyn Nguyen Portfolio
description: Frosted reading panes over a slow, soft color field, in light and dark.
colors:
  accent: "#1d4ed8"
  accent-ink: "#ffffff"
  accent-dark: "#93c5fd"
  accent-ink-dark: "#0b1530"
  field: "#eef0f7"
  field-dark: "#0b0e1a"
  wash-blue: "rgba(147, 197, 253, 0.55)"
  wash-sky: "rgba(125, 211, 252, 0.55)"
  wash-mint: "rgba(153, 246, 228, 0.5)"
  wash-blue-dark: "rgba(37, 99, 235, 0.3)"
  wash-sky-dark: "rgba(14, 116, 144, 0.32)"
  wash-mint-dark: "rgba(13, 148, 136, 0.24)"
  ink: "#141a2e"
  ink-2: "#474e66"
  ink-3: "#5d6480"
  ink-dark: "#e8eaf3"
  ink-2-dark: "#b2b8cc"
  ink-3-dark: "#9aa1b9"
  glass: "rgba(255, 255, 255, 0.52)"
  glass-strong: "rgba(255, 255, 255, 0.74)"
  glass-edge: "rgba(255, 255, 255, 0.9)"
  glass-line: "rgba(20, 26, 46, 0.13)"
  rule: "rgba(20, 26, 46, 0.1)"
  chip: "rgba(20, 26, 46, 0.05)"
  glass-dark: "rgba(22, 26, 44, 0.56)"
  glass-strong-dark: "rgba(22, 26, 44, 0.74)"
  glass-edge-dark: "rgba(255, 255, 255, 0.1)"
  glass-line-dark: "rgba(255, 255, 255, 0.07)"
  rule-dark: "rgba(255, 255, 255, 0.08)"
  chip-dark: "rgba(255, 255, 255, 0.06)"
typography:
  display:
    fontFamily: "Schibsted Grotesk, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(2.75rem, 7vw, 4.75rem)"
    fontWeight: 750
    lineHeight: 1
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Schibsted Grotesk, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(1.5rem, 2.4vw, 1.875rem)"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Schibsted Grotesk, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1.1875rem"
    fontWeight: 700
    lineHeight: 1.35
    letterSpacing: "-0.01em"
  subtitle:
    fontFamily: "Schibsted Grotesk, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(1.0625rem, 1.6vw, 1.25rem)"
    fontWeight: 600
  body:
    fontFamily: "Schibsted Grotesk, ui-sans-serif, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Schibsted Grotesk, ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 600
  date:
    fontFamily: "Schibsted Grotesk, ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 600
    lineHeight: 1.45
    fontFeature: "tnum"
  small:
    fontFamily: "Schibsted Grotesk, ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
  tag:
    fontFamily: "Schibsted Grotesk, ui-sans-serif, system-ui, sans-serif"
    fontSize: "0.8125rem"
    fontWeight: 500
rounded:
  pane: "20px"
  pane-mobile: "18px"
  nav: "16px"
  button: "12px"
  icon: "11px"
  control: "10px"
  focus: "8px"
  pill: "999px"
spacing:
  gutter: "16px"
  container: "1080px"
  pane: "32px"
  pane-mobile: "20px"
  ledger-x: "32px"
  ledger-x-mobile: "20px"
  dates-column: "188px"
  row-column-gap: "32px"
  row-y: "clamp(20px, 2.6vw, 28px)"
  section: "clamp(40px, 6vw, 72px)"
  contact: "48px"
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.accent-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.button}"
    padding: "8px 16px"
    height: "40px"
  button-outline:
    textColor: "{colors.accent}"
    typography: "{typography.label}"
    rounded: "{rounded.button}"
    padding: "8px 16px"
    height: "40px"
  button-ghost:
    backgroundColor: "{colors.glass}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.button}"
    padding: "8px 16px"
    height: "40px"
  button-ghost-hover:
    backgroundColor: "{colors.glass-strong}"
  icon-button:
    textColor: "{colors.ink-2}"
    rounded: "{rounded.icon}"
    size: "38px"
  icon-button-hover:
    backgroundColor: "{colors.chip}"
    textColor: "{colors.ink}"
  nav-bar:
    backgroundColor: "{colors.glass-strong}"
    rounded: "{rounded.nav}"
    padding: "8px 8px 8px 18px"
  nav-link:
    textColor: "{colors.ink-2}"
    rounded: "{rounded.control}"
    padding: "6px 10px"
  nav-link-hover:
    backgroundColor: "{colors.chip}"
    textColor: "{colors.ink}"
  pane:
    backgroundColor: "{colors.glass}"
    rounded: "{rounded.pane}"
    padding: "{spacing.pane}"
  ledger-pane:
    backgroundColor: "{colors.glass}"
    rounded: "{rounded.pane}"
    padding: "6px 32px"
  tag:
    backgroundColor: "{colors.chip}"
    textColor: "{colors.ink-2}"
    typography: "{typography.tag}"
    rounded: "{rounded.pill}"
    padding: "3px 10px"
---

# Design System: Havyn Nguyen Portfolio

## Overview

**Creative North Star: "The Frosted Ledger"**

A single reading column of frosted glass panes floats over a slow, soft color field. The glass is structural, not decorative: it separates layers (the sticky nav over scrolling content, ledger panes over the field) and every pane holds text meant to be skimmed. The field is three large, low-saturation washes (blue, sky, mint) that drift over 48 seconds; the panes blur and saturate whatever passes beneath them.

Density is calm and editorial. Content is organised as ledgers: rows with a fixed dates column on the left and role, company and detail on the right, separated by hairline rules. One grotesk carries every role, with weight and tracking doing the hierarchy work. Blue is the only hue in the interface itself; it marks links, the primary action and the list markers.

Both themes are first-class. Light is milky white glass over a pale cool field; dark is smoked glass over deep ink with the same washes dimmed. The theme follows `prefers-color-scheme` unless the visitor picks one with the nav toggle, which persists the choice.

**Key Characteristics:**
- Frosted panes (`blur(22px) saturate(150%)`) with a bright inset top edge and a soft, low offset shadow.
- A fixed, slowly drifting radial-wash field behind everything; never a flat background.
- Ledger rows: 188px dates column, tabular numerals, hairline rules between rows.
- One typeface (Schibsted Grotesk, self-hosted, variable 400 to 900).
- One accent hue (blue), inverted per theme.
- A pointer-following specular highlight on panes; field drift and highlight both off under reduced motion.

## Colors

A cool neutral world with one blue voice, mirrored across a light and a dark theme.

### Primary
- **Ledger Blue** (accent / accent-dark): links, the primary button fill, the outline button tint, focus rings, selection tint and list markers. Deep cobalt on light, pale blue on dark, with its paired button-text color (accent-ink / accent-ink-dark).

### Neutral
- **Cool Paper Field** (field) and **Deep Ink Field** (field-dark): the page ground under the washes; also the `theme-color` per theme.
- **Field Washes** (wash-blue, wash-sky, wash-mint and their dark counterparts): large radial gradients on the fixed field layer only. A fourth wash reuses blue at 55% strength.
- **Ink ramp** (ink, ink-2, ink-3 and dark counterparts): ink for headings and names; ink-2 for body copy, bullets, dates and nav links; ink-3 for meta lines, locations, labels and the footer.
- **Glass** (glass, glass-strong, glass-edge, glass-line): pane fill, the denser nav and no-backdrop-filter fallback fill, the bright inset top edge, and the 1px pane border.
- **Rule** (rule): 1px hairlines between ledger rows and above contact items.
- **Chip** (chip): tag fill and the hover fill for nav links and the icon button.

### Named Rules
**The One Voice Rule.** Blue is the only interface hue. The washes are atmosphere on the field layer; they never color text, borders or controls.

**The Paired Theme Rule.** Every color token has a light and a dark value, defined once on `:root`, again under `[data-theme="dark"]`, and again under `prefers-color-scheme: dark` for `:root:not([data-theme="light"])`. A new token ships in all three blocks or not at all.

## Typography

**Display Font:** Schibsted Grotesk (with ui-sans-serif, system-ui, sans-serif)
**Body Font:** Schibsted Grotesk
**Label/Mono Font:** Schibsted Grotesk with tabular numerals for dates

**Character:** A single sturdy news grotesk; tight negative tracking at display size, plain at body size. Hierarchy comes from weight (400, 500, 600, 700, 750) and tracking, not from a second family.

### Hierarchy
- **Display** (750, fluid 2.75 to 4.75rem, line-height 1, -0.035em, balanced wrap): the name in the intro only.
- **Headline** (700, fluid 1.5 to 1.875rem, 1.2, -0.02em): section titles, sitting outside the pane above it. The contact pane title steps up to `clamp(1.75rem, 3.4vw, 2.5rem)`.
- **Title** (700, 1.1875rem, 1.35, -0.01em): ledger row titles and pane titles; the trailing organisation drops to weight 500 in ink-2.
- **Subtitle** (600, fluid 1.0625 to 1.25rem): the one-line role under the name.
- **Body** (400, 1rem, 1.6): bullets and descriptions capped at 72ch; the intro lede is 1.0625rem capped at 62ch.
- **Label** (600, 0.9375rem): buttons, nav links (500), inline links, skill terms.
- **Date** (600, 0.9375rem, tabular numerals): the dates column; the location under it is 400 in ink-3 with normal numerals.
- **Small** (400, 0.875rem): contact item labels and the footer.
- **Tag** (500, 0.8125rem): stack chips.

### Named Rules
**The Tabular Dates Rule.** Dates always render with `font-variant-numeric: tabular-nums` so ranges align down the ledger.

**The One Family Rule.** Schibsted Grotesk is the only typeface. Add weight or tracking, never a second family.

## Layout

A single centred column, `min(1080px, 100% - 32px)`. The sticky nav pane sits 12px from the top; anchor jumps use a 96px scroll padding to clear it. The intro is compact (top padding `clamp(48px, 9vh, 88px)`) so the first ledger pane starts inside the desktop fold. Sections are spaced `clamp(40px, 6vw, 72px)` apart.

Ledger rows are a two-column grid: a 188px dates column and a flexible content column, 32px apart, with fluid vertical padding of 20 to 28px. A lead row (the featured project) drops the dates column. The About area splits 0.9fr / 1.1fr. Contact items form a two-column grid with 12px / 32px gaps.

Breakpoints: at 860px the nav links hide and the About split stacks. At 640px panes and ledgers pad 20px, the pane radius drops to 18px, ledger rows collapse to one column with the location inline after a middle dot, intro actions become a two-column grid, and contact items stack.

## Elevation & Depth

Depth is three layers: the drifting field, frosted panes, and the sticky nav pane above them. Panes get depth from backdrop blur plus a bright 1px inset top edge and a soft, low two-part shadow; there are no hard or offset-block shadows. The nav uses the denser glass-strong fill so scrolling content reads cleanly beneath it. Without `backdrop-filter` support, panes fall back to glass-strong.

### Shadow Vocabulary
- **Pane, light** (`0 1px 2px rgba(20, 26, 46, 0.05), 0 12px 32px -12px rgba(40, 30, 90, 0.18)`): every glass pane, combined with `inset 0 1px 0` glass-edge.
- **Pane, dark** (`0 1px 2px rgba(0, 0, 0, 0.3), 0 16px 40px -16px rgba(0, 0, 0, 0.6)`): the same role in dark.
- **Primary button** (`0 1px 2px rgba(15, 18, 34, 0.18), 0 4px 10px -4px rgba(15, 18, 34, 0.28)`), deepening on hover to `0 1px 2px rgba(15, 18, 34, 0.2), 0 8px 16px -6px rgba(15, 18, 34, 0.32)`.

### Named Rules
**The Glass Is Structure Rule.** Glass appears only where it separates a layer: the nav and content panes (plus ghost buttons that sit on the field). Never frost small decorative badges or stickers.

**The Specular Rule.** Panes marked for it carry a 420px radial highlight that follows a fine pointer and fades in over 400ms. It is disabled for coarse pointers and under `prefers-reduced-motion`, as is the field drift.

## Shapes

Soft, generous rounding that tightens as elements get smaller: panes 20px (18px on small screens), nav 16px, buttons 12px, icon button 11px, nav links and the skip link 10px, focus ring 8px, tags full pill. Borders are 1px and low contrast (glass-line on panes, rule between rows). Icons are 16px-grid line drawings at 1.6 stroke with round caps, drawn inline from an SVG sprite.

## Components

### Buttons
- **Shape:** gently rounded (12px), minimum 40px tall, 8px / 16px padding, label weight 600 with an optional 16px leading line icon.
- **Primary:** blue fill with accent-ink text and the primary button shadow; lifts 1px on hover. Used for the resume action.
- **Outline:** blue text on a 9% blue tint with a 42% blue 1px border; tint rises to 15% on hover. Used for the nav resume link.
- **Ghost:** a small glass pane (glass fill, glass-line border, inset glass-edge, 14px blur) with ink text; goes to glass-strong and lifts 1px on hover. Used for secondary profile and email links.
- **Transitions:** transform on `cubic-bezier(0.16, 1, 0.3, 1)` at 200ms; motion and lift removed under reduced motion.

### Chips
- **Style:** stack tags as full pills, chip fill, ink-2 text, 0.8125rem weight 500, 3px / 10px padding, 6px apart. Static, not interactive.

### Cards / Containers
- **Corner Style:** 20px.
- **Background:** glass, with backdrop blur 22px and saturate 150%.
- **Shadow Strategy:** pane shadow plus inset top edge (see Elevation & Depth).
- **Border:** 1px glass-line.
- **Internal Padding:** 32px for text panes, 6px / 32px for ledger panes (rows supply their own vertical padding), 48px for the contact pane.

### Navigation
- **Style:** a sticky glass-strong pane, 16px radius: name at weight 700 left, section links centred, theme toggle and outline resume button right.
- **Links:** ink-2 at 0.9375rem weight 500, 10px radius; hover fills with chip and darkens to ink. Hidden below 860px.
- **Theme toggle:** 38px transparent icon button with an 18px moon or sun line icon.

### Ledger Row (signature)
The defining pattern for experience, open source, projects and leadership: dates column (tabular, ink-2, location beneath in ink-3), then a title with a lighter organisation, a meta line in ink-3, blue-tinted bullet markers, optional tags and a row of inline arrow links. Rows inside one pane are divided by 1px rules.

### Links
Accent colored, 1px underline offset 3px, thickening to 2px on hover. Action-style links (row links, contact values) drop the underline at rest and show it on hover. Focus is a 2px accent outline at 3px offset with 8px radius.

## Do's and Don'ts

### Do:
- **Do** put new list-like content in a ledger pane with the 188px tabular dates column.
- **Do** define every new color in both themes and in all three theme blocks.
- **Do** keep the field (washes plus 48s drift) behind every page, and switch drift and specular highlight off under reduced motion.
- **Do** keep body measure at 72ch or less and section titles outside their panes.
- **Do** use the 16px line-icon sprite style (1.6 stroke, round caps) for any new icon.

### Don't:
- **Don't** introduce a second hue for interface elements; washes stay on the field layer.
- **Don't** add a second typeface.
- **Don't** frost decorative stickers or badges; glass separates layers.
- **Don't** use hard or offset-block shadows; depth comes from blur, the inset edge and the soft pane shadow.
- **Don't** replace the ledger with a grid of same-size project cards or a full-height hero.

## Revision 2026-12-10: performance and accent

The owner found the site laggy and did not want purple. These rules override the earlier sections:

- The accent is cobalt blue (`#1d4ed8` light, `#93c5fd` dark). The washes are blue, mint and sky.
- The field is static: no drift animation.
- Only the sticky nav uses `backdrop-filter` (blur 12px). Content panes use a denser translucent fill (`--glass` 0.64 light, 0.68 dark) with no backdrop blur. A live blur on a dozen large panes re-rendered on every scroll frame.
- The pointer-following specular highlight is gone, along with its script and the `--spec` token.
- Organization rows (experience, open source, the VSA project, leadership) and the education school line carry a 40px logo tile: white fill, 10px radius, 1px glass-line border. Logos are the organizations' own public icons (site favicons, GitHub org avatars, the UCSD seal from Wikimedia Commons, Simple Icons for Amazon), resized to 96px and stored in `logos/`. They are decorative (`alt=""`) because the organization name is in the heading. On phones the bullets and project details span the full width under the logo.
- About stacks Education and Technical skills as two full-width panes. Skills is a definition list in three columns (two under 860px, one under 640px).
