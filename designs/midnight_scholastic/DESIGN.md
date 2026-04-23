---
name: Midnight Scholastic
colors:
  surface: '#121314'
  surface-dim: '#121314'
  surface-bright: '#38393a'
  surface-container-lowest: '#0d0e0f'
  surface-container-low: '#1b1c1d'
  surface-container: '#1f2021'
  surface-container-high: '#292a2b'
  surface-container-highest: '#343536'
  on-surface: '#e3e2e3'
  on-surface-variant: '#c3c6d5'
  inverse-surface: '#e3e2e3'
  inverse-on-surface: '#303031'
  outline: '#8d909e'
  outline-variant: '#434653'
  surface-tint: '#b1c5ff'
  primary: '#b1c5ff'
  on-primary: '#002c70'
  primary-container: '#3366cc'
  on-primary-container: '#e7ebff'
  inverse-primary: '#2259bf'
  secondary: '#c2c7cc'
  on-secondary: '#2c3135'
  secondary-container: '#42474b'
  on-secondary-container: '#b1b6ba'
  tertiary: '#dcc661'
  on-tertiary: '#393000'
  tertiary-container: '#bfab49'
  on-tertiary-container: '#4a3f00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d9e2ff'
  primary-fixed-dim: '#b1c5ff'
  on-primary-fixed: '#001946'
  on-primary-fixed-variant: '#00419d'
  secondary-fixed: '#dfe3e8'
  secondary-fixed-dim: '#c2c7cc'
  on-secondary-fixed: '#171c20'
  on-secondary-fixed-variant: '#42474b'
  tertiary-fixed: '#f9e37a'
  tertiary-fixed-dim: '#dcc661'
  on-tertiary-fixed: '#211b00'
  on-tertiary-fixed-variant: '#524600'
  background: '#121314'
  on-background: '#e3e2e3'
  surface-variant: '#343536'
typography:
  headline-lg:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Public Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 16px
  margin: 24px
---

# Midnight Scholastic Design System

## Brand & Style

Midnight Scholastic is a design system built for authoritative, information-dense environments that require a balance of traditional academic credibility and modern digital efficiency. The brand personality is professional, reliable, and sophisticated.

By utilizing a dark-mode-first approach with a high-contrast serif-and-sans typography pairing, the style leans into **Corporate / Modern** with a touch of **Minimalism**. It avoids unnecessary decoration, focusing instead on clear hierarchy and functional elegance.

## Colors

The palette is optimized for a deep dark-mode experience, prioritizing legibility and reduced eye strain.

- **Primary (#3366cc):** A stable, scholarly blue used for primary actions, active states, and key branding elements.
- **Secondary (#54595d):** A cool slate gray used for supporting UI elements and less-prominent components.
- **Tertiary (#fee77e):** A muted gold highlight used sparingly for accents, warnings, or to draw attention to critical insights.
- **Neutral (#202122):** The foundation of the interface, providing a rich, dark charcoal background.

## Typography

The system employs a multi-font strategy to differentiate information types:

- **Headlines (Noto Serif):** Brings a classic, editorial feel to the UI, signaling importance and narrative flow.
- **Body (Inter):** A highly legible sans-serif designed for screen reading, used for all primary content.
- **Labels (Public Sans):** A clean, neutral sans-serif used for metadata, buttons, and functional UI micro-copy.

## Layout & Spacing

The system utilizes a **Fluid Grid** model with a base-4 rhythmic scale. This ensures consistency across diverse screen sizes while maintaining a dense but readable information architecture. Vertical rhythm is strictly enforced using a 4px base unit, creating a structured, professional alignment.

## Elevation & Depth

In this dark-mode environment, depth is conveyed through **Tonal Layers**.

- **Surface Level:** The base neutral color.
- **Raised Level:** Slightly lighter variations of the neutral background for containers.
- **Overlay Level:** Subtle, low-opacity borders in the secondary gray to define boundaries.

## Shapes

The shape language is **Soft**, providing a modern and refined aesthetic.

- **Base Components:** 4px (0.25rem) corner radius (e.g., buttons, inputs).
- **Large Containers:** 8px (0.5rem) corner radius (e.g., cards, modals).

## Components

- **Buttons:** Primary buttons are solid Blue (#3366cc) with 4px rounded corners.
- **Input Fields:** Dark backgrounds with a 1px Secondary Gray border; Blue focus states.
- **Cards:** Backgrounds use a raised tonal layer with 8px rounded corners and subtle border definitions.
- **Chips:** Small, Pill-shaped elements using the Label font for high-density categorization.
