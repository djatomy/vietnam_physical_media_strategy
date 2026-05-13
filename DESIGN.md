---
name: Quiet Pressure
colors:
  surface: '#12131a'
  surface-dim: '#12131a'
  surface-bright: '#383940'
  surface-container-lowest: '#0c0e14'
  surface-container-low: '#1a1b22'
  surface-container: '#1e1f26'
  surface-container-high: '#282a31'
  surface-container-highest: '#33343c'
  on-surface: '#e2e1eb'
  on-surface-variant: '#c7c6ca'
  inverse-surface: '#e2e1eb'
  inverse-on-surface: '#2f3037'
  outline: '#919094'
  outline-variant: '#46464a'
  surface-tint: '#c8c6c7'
  primary: '#c8c6c7'
  on-primary: '#313031'
  primary-container: '#0a0a0b'
  on-primary-container: '#7a797a'
  inverse-primary: '#5f5e5f'
  secondary: '#c6c6c7'
  on-secondary: '#2f3131'
  secondary-container: '#454747'
  on-secondary-container: '#b4b5b5'
  tertiary: '#b6c4ff'
  on-tertiary: '#002780'
  tertiary-container: '#000729'
  on-tertiary-container: '#3f6dff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e5e2e3'
  primary-fixed-dim: '#c8c6c7'
  on-primary-fixed: '#1c1b1c'
  on-primary-fixed-variant: '#474647'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c7'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#454747'
  tertiary-fixed: '#dce1ff'
  tertiary-fixed-dim: '#b6c4ff'
  on-tertiary-fixed: '#001551'
  on-tertiary-fixed-variant: '#0039b3'
  background: '#12131a'
  on-background: '#e2e1eb'
  surface-variant: '#33343c'
typography:
  display-xl:
    fontFamily: Montserrat
    fontSize: 120px
    fontWeight: '700'
    lineHeight: 110%
    letterSpacing: -0.04em
  display-lg:
    fontFamily: Montserrat
    fontSize: 80px
    fontWeight: '700'
    lineHeight: 110%
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '600'
    lineHeight: 120%
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 130%
  body-lg:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '400'
    lineHeight: 160%
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 160%
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 100%
    letterSpacing: 0.1em
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 32px
  margin-desktop: 80px
  margin-mobile: 24px
  section-padding: 160px
---

## Brand & Style

This design system is built on the concept of **Quiet Pressure**: the silent but absolute authority of large-scale urban infrastructure. It targets C-suite executives and strategy consultants who value precision, scale, and long-term investment over fleeting trends.

The aesthetic blends **Future-Industrialism** with a **Minimalist Strategy Deck** approach. It evokes the feeling of a rain-slicked nocturnal Ho Chi Minh City street—disciplined, high-contrast, and glowing with professional intent.

**Key visual drivers:**
- **Strategic Precision:** Elements are aligned to a strict grid, mimicking the layout of a premium consultancy presentation.
- **Urban Noir:** A dark-mode first approach that utilizes deep charcoals and silver to ground the brand in physical materials like steel and asphalt.
- **Architectural Whitespace:** Massive clear zones that force focus onto large-scale typography and high-fidelity photography.

## Colors

The palette is designed for high-contrast impact, ensuring every element feels intentional and high-stakes.

- **Base (Deep Charcoal):** `#0A0A0B`. This is not a flat black, but a deep, atmospheric ink color that provides the "Nocturnal" backdrop.
- **Foreground (Stark White):** `#FFFFFF`. Used for primary headings and critical information to create an uncompromising visual hierarchy.
- **Accent (Corporate Blue):** `#0055FF`. A sharp, electric blue used sparingly for interactive elements, representing data, connectivity, and strategic intelligence.
- **Material (Brushed Silver):** `#A1A1AA`. Used for borders, captions, and secondary text to mimic the appearance of industrial metals.

Avoid any mid-tone grays that dilute the contrast. The interface should feel like it was carved out of light and shadow.

## Typography

This design system utilizes an aggressive typographic scale to communicate authority. 

- **Headings (Montserrat):** Bold and geometric. Use `display-xl` for hero sections with tight tracking to create a "blocky," structural feel. Headings should feel like architectural signage.
- **Body (Inter):** Chosen for its systematic, utilitarian clarity. It provides a neutral balance to the expressive headings.
- **Labels:** Always in uppercase with increased letter spacing to mimic technical blueprints or industrial serial numbers.

**Implementation Note:** On mobile, `display-xl` should scale down to `headline-md` (48px) to maintain legibility while preserving the "large type" aesthetic.

## Layout & Spacing

The layout philosophy follows a **Fixed Strategic Grid**. Content is housed within a 12-column grid that prioritizes vast margins to convey a "premium" sense of space.

- **The 8px Rule:** All spatial increments are multiples of 8px.
- **Section Breathing:** Use large vertical padding (`section-padding`) to separate ideas. Each scroll should feel like a new chapter in a high-end strategy deck.
- **Asymmetric Balance:** Align text to the left 6 columns while leaving the right 6 columns for high-fidelity photography or significant whitespace. This creates the "Quiet Pressure" vibe—powerful but not crowded.
- **Responsive Behavior:** On mobile, the 12-column grid collapses to a 4-column layout with 24px margins. Typography remains the dominant element.

## Elevation & Depth

This design system rejects traditional soft shadows in favor of **Structural Layering** and **Industrial Borders**.

- **Subtle Borders:** Depth is created using 1px borders in `#A1A1AA` at 20% opacity. This defines sections without adding bulk.
- **Nocturnal Glass:** For overlays or navigation bars, use a heavy backdrop blur (20px+) with a slightly translucent charcoal fill. This simulates the effect of looking through a rain-streaked window at night.
- **High-Contrast Cutouts:** Elements do not sit "on top" of the surface; they are integrated into the grid. Use sharp transitions from dark backgrounds to stark white containers to signal "active" zones.
- **Zero Shadow Policy:** Avoid drop shadows. Use tonal shifts (slightly lighter charcoals) to indicate interactivity or elevation.

## Shapes

The shape language is **Strictly Industrial**. 

- **Sharp Edges:** Use 0px border radius for all primary components (buttons, cards, images). This reinforces the "Physical Infrastructure" theme and suggests precision engineering.
- **Rectilinear Containers:** All containers must follow the grid perfectly. Avoid organic shapes or rounded "friendly" corners.
- **Thin Strokes:** Use 1px or 0.5px silver strokes to define boundaries. The goal is to look like a CAD drawing—technical, thin, and deliberate.

## Components

### Buttons
- **Primary:** Stark white background with charcoal Montserrat bold text. No border. Sharp corners.
- **Secondary:** Transparent background with a 1px silver border. Blue accent text on hover.
- **Interaction:** On hover, primary buttons should shift to the Corporate Blue accent. Transitions must be "Snappy" (200ms ease-out).

### Cards & Containers
- Containers should have no fill (ghost cards) or a very dark charcoal fill (`#121214`).
- Use a 1px top border only to separate list items or grid sections, creating a "stacked" blueprint look.

### Input Fields
- Underline style only. A 1px silver line that turns Blue on focus. Labels sit above in `label-caps`.

### Photography
- Imagery must be high-shutter-speed, high-resolution nocturnal shots of Vietnam.
- Focus on textures: wet pavement, glowing neon reflections, brushed steel, and massive infrastructure (bridges, cranes).
- Apply a slight desaturation or a cool-blue tint to align with the "Quiet Pressure" theme.

### Navigation
- Minimalist top bar. Left-aligned logo, right-aligned utilitarian links in `label-caps`. Use a 1px bottom border to anchor the header to the viewport.