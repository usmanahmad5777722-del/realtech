---
name: Industrial Precision
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#43474f'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#737780'
  outline-variant: '#c3c6d1'
  surface-tint: '#3a5f94'
  primary: '#001e40'
  on-primary: '#ffffff'
  primary-container: '#003366'
  on-primary-container: '#799dd6'
  inverse-primary: '#a7c8ff'
  secondary: '#006e2f'
  on-secondary: '#ffffff'
  secondary-container: '#6bff8f'
  on-secondary-container: '#007432'
  tertiary: '#101f2f'
  on-tertiary: '#ffffff'
  tertiary-container: '#263445'
  on-tertiary-container: '#8e9db1'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d5e3ff'
  primary-fixed-dim: '#a7c8ff'
  on-primary-fixed: '#001b3c'
  on-primary-fixed-variant: '#1f477b'
  secondary-fixed: '#6bff8f'
  secondary-fixed-dim: '#4ae176'
  on-secondary-fixed: '#002109'
  on-secondary-fixed-variant: '#005321'
  tertiary-fixed: '#d4e4fa'
  tertiary-fixed-dim: '#b9c8de'
  on-tertiary-fixed: '#0d1c2d'
  on-tertiary-fixed-variant: '#39485a'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display-lg:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: 0.02em
  display-lg-mobile:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: 0.02em
  headline-md:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.01em
  headline-sm:
    fontFamily: Montserrat
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
  stack-section: 120px
---

## Brand & Style
The design system for REALTECH embodies "Engineering Excellence." It merges the rugged reliability of industrial manufacturing with the refined aesthetics of a premium technology brand. The style is a hybrid of **Modern Corporate** and **Glassmorphism**, creating a high-tech environment that feels both established and innovative.

The UI should evoke a sense of precision, cleanliness, and large-scale capability. We utilize heavy whitespace, subtle technical line patterns (reminiscent of blueprints or CAD grids), and translucent layers to suggest the transparency of modern sustainable manufacturing processes.

## Colors
The palette is rooted in **Deep Royal Blue**, signaling engineering authority and structural integrity. **Fresh Green** is used surgically to highlight sustainability initiatives, innovation milestones, and "Go" states.

- **Primary (#003366):** Used for headers, primary actions, and brand-heavy backgrounds.
- **Secondary (#22C55E):** Used for success states, sustainability badges, and call-to-action accents.
- **Surface & Background:** The main canvas is pure White (#FFFFFF), with #F8FAFC (Cool Gray) used for section staggering and container backgrounds to maintain a "clean-room" laboratory feel.
- **Metallic Accents:** Linear gradients from #CBD5E1 to #F1F5F9 simulate brushed aluminum for dividers and subtle border treatments.

## Typography
We utilize a dual-typeface system to balance impact with utility. 

**Montserrat** is used for headings to provide a geometric, high-tech architectural feel. Generous letter spacing (0.02em) should be applied to all uppercase display text to enhance the premium "industrial gallery" aesthetic.

**Inter** is the workhorse for all functional text, data displays, and body copy. It provides maximum legibility for technical specifications and manufacturing reports. Use "label-caps" for overlines and small technical indicators.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy on desktop to maintain a controlled, editorial look, transitioning to a fluid layout for mobile devices.

- **Grid:** 12-column grid with 24px gutters.
- **Section Spacing:** Use generous vertical padding (120px+) between major sections to emphasize the premium nature of the brand.
- **Technical Patterns:** Backgrounds should occasionally feature a "CAD grid" — a 40px square repeating pattern using a 1px stroke of #E2E8F0, providing a subtle technical texture behind cards and 3D assets.

## Elevation & Depth
This design system uses **Glassmorphism** to represent modern transparency and precision.

1.  **Level 0 (Base):** Clean #FFFFFF background with optional CAD grid pattern.
2.  **Level 1 (Cards):** Soft, diffused shadows (Blur: 30px, Opacity: 0.05, Color: #003366) with a 1px solid border in #F1F5F9.
3.  **Level 2 (Glass Overlays):** Used for navigation bars and interactive modals. Apply `backdrop-filter: blur(12px)` with a semi-transparent white fill (Alpha: 0.7).
4.  **Accents:** Use outer glows (Primary or Secondary color) with very low opacity (10%) to highlight active 3D components or sustainability milestones.

## Shapes
The shape language is **Soft (0.25rem)**. While consumer brands use heavy rounding, an industrial manufacturer requires a more structured, rectangular feel to suggest strength and precision. 

- Use **0.25rem** for standard buttons and inputs.
- Use **0.5rem (rounded-lg)** for content cards.
- **Exceptions:** Use "pill-shaped" only for status tags (e.g., "In Production" or "Eco-Friendly").

## Components
- **Buttons:** Primary buttons use the Deep Royal Blue with white text. Hover states should introduce a subtle metallic silver gradient. Secondary buttons use a "Ghost" style with Primary Blue borders.
- **3D Hover Cards:** Cards containing product imagery should feature a subtle 5-degree tilt effect on hover, accompanied by an increased shadow spread to simulate the physical lifting of a precision-moulded part.
- **Interactive Timelines:** Use a 2px vertical "track" in metallic silver. Completed milestones glow in Fresh Green; future milestones are outlined in Neutral Gray.
- **Animated Counters:** Large display numbers for "Units Produced" or "CO2 Saved" should use a monospaced variant of Inter for stable numerical alignment during transitions.
- **Inputs:** Fields should have a 1px border. On focus, the border transitions to Primary Blue with a 4px soft outer glow in the same color.
- **Chips/Badges:** Use small, pill-shaped tags with #F8FAFC backgrounds for technical specs (e.g., "Polypropylene", "30% Recycled").