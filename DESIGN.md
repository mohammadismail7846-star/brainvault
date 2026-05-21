---
name: Kinetic Cyber
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#bbc9cf'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#859399'
  outline-variant: '#3c494e'
  surface-tint: '#4cd6ff'
  primary: '#a4e6ff'
  on-primary: '#003543'
  primary-container: '#00d1ff'
  on-primary-container: '#00566a'
  inverse-primary: '#00677f'
  secondary: '#ecb2ff'
  on-secondary: '#520071'
  secondary-container: '#cf5cff'
  on-secondary-container: '#480063'
  tertiary: '#ffd59c'
  on-tertiary: '#442b00'
  tertiary-container: '#feb127'
  on-tertiary-container: '#6b4700'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#b7eaff'
  primary-fixed-dim: '#4cd6ff'
  on-primary-fixed: '#001f28'
  on-primary-fixed-variant: '#004e60'
  secondary-fixed: '#f8d8ff'
  secondary-fixed-dim: '#ecb2ff'
  on-secondary-fixed: '#320047'
  on-secondary-fixed-variant: '#74009f'
  tertiary-fixed: '#ffddb1'
  tertiary-fixed-dim: '#ffba49'
  on-tertiary-fixed: '#291800'
  on-tertiary-fixed-variant: '#624000'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '800'
    lineHeight: 56px
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 34px
    letterSpacing: -0.02em
  title-md:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-base:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-bold:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-margin-mobile: 16px
  container-margin-desktop: 32px
  gutter-sm: 12px
  gutter-lg: 24px
---

## Brand & Style

This design system is engineered for high-octane engagement and viral stickiness. It captures a "Cyber-Kinetic" aesthetic—a fusion of premium gaming interfaces and Gen-Z social media trends. The goal is to evoke a sense of speed, precision, and digital luxury. 

The UI prioritizes a **Dark + Neon** philosophy, utilizing deep obsidian voids to make electric accents feel three-dimensional. The style is a hybrid of **Glassmorphism** and **High-Contrast Bold**, creating a tactile environment where elements appear as glowing glass shards floating in a digital ether. Interactions must feel instantaneous and "juicy," rewarding every click with subtle glows and haptic-inspired visual feedback.

## Colors

The palette is anchored by **Deep Charcoal (#0A0A0A)** to ensure infinite depth and maximum contrast. 

- **Primary (Neon Blue):** Used for core actions, progress indicators, and "active" states. It represents the "logic" of the puzzle.
- **Secondary (Electric Purple):** Used for rewards, rare items, and "premium" UI moments. It represents the "magic" and "mystery" of the verse.
- **Gradients:** The primary-to-secondary gradient should be used sparingly for high-impact elements like "Level Up" buttons or rare puzzle chips to drive dopamine-loop interactions.
- **Success/Error:** Use a high-saturation Emerald (#00FF94) for success and a Vivid Crimson (#FF005C) for errors, ensuring they hum against the dark background.

## Typography

The typography system relies on **Inter** for its clinical precision and excellent readability at small sizes. 

- **Headlines:** Use heavy weights (Bold/ExtraBold) with tight letter spacing to create a compact, "editorial" impact.
- **Micro-copy:** Labels and metadata should use the `label-bold` style with increased letter spacing and uppercase casing to mimic technical HUD (Heads-Up Display) aesthetics.
- **Readability:** On dark backgrounds, avoid pure white (#FFFFFF) for long-form body text; use a slightly muted off-white (#E0E0E0) to reduce eye strain while maintaining high contrast.

## Layout & Spacing

This design system uses a **fluid, mobile-first grid** system. The layout should feel "locked-in" yet flexible, drawing inspiration from modern gaming dashboards.

- **Grid:** Use a 4-column grid for mobile and a 12-column grid for desktop. 
- **Rhythm:** An 8px base unit governs all dimensions. Elements should be grouped into logical "pods" (cards) with consistent internal padding of 16px or 24px.
- **Safe Areas:** Ensure bottom-heavy navigation (for one-handed mobile use) with a clear 24px bottom-margin buffer to accommodate OS-level swipe gestures.

## Elevation & Depth

Depth is not achieved through shadows, but through **Tonal Layering** and **Backdrop Blurs**.

1.  **Layer 0 (Base):** The deep #0A0A0A canvas.
2.  **Layer 1 (Cards/Panels):** Semi-transparent surfaces (White at 5-8% opacity) with a `20px` backdrop blur. 
3.  **Borders:** Use thin, 1px "inner-glow" borders. These should be white at 15% opacity on the top and left, and primary/secondary colors at 20% opacity on the bottom and right to simulate a light source.
4.  **Outer Glows:** Interactive elements (buttons, active puzzle pieces) should have a soft `12px` outer glow (drop shadow) using their own color at 30% opacity to simulate neon light reflecting off the glass.

## Shapes

The shape language is **"Geometric Soft."** 

Elements use a `0.5rem` (8px) base radius to maintain a modern, friendly feel while still appearing precise. Larger containers (cards, modal sheets) should scale up to `1rem` or `1.5rem` to create a "nested" visual hierarchy. Avoid sharp 0px corners, as they feel too industrial/aggressive for a "viral" entertainment platform.

## Components

### Buttons
- **Primary:** Gradient fill (Primary to Secondary), bold white text, and a persistent soft glow. On hover/active, the glow intensity should increase by 50%.
- **Ghost:** Thin 1px primary-colored border with a 5% primary-colored background fill.

### Cards (The "Glass" Container)
- All cards must use `backdrop-filter: blur(20px)`.
- Background should be a subtle dark tint (#FFFFFF at 5% opacity).
- Borders are essential for visibility against the dark background.

### Input Fields
- Dark backgrounds (#000000) with a 1px border that "activates" by glowing primary blue when focused.
- Placeholder text in a muted gray to emphasize the dark theme.

### Chips & Badges
- Used for categories (e.g., "Hard", "Timed", "Daily"). 
- Pill-shaped with high-saturation backgrounds and black text for maximum "pop" and legibility.

### Progress Bars
- Use a dual-layered approach: a dark "track" and a glowing, neon-blue "fill" that features a subtle animated shine moving across it to indicate life and activity.

### Navigation
- A bottom "dock" utilizing heavy glassmorphism and haptic-ready icons. The active state should be indicated by a neon dot or a vertical glow line above the icon.