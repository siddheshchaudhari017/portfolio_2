---
name: Obsidian Precision
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#20201f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e5e2e1'
  on-surface-variant: '#c4c7c7'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c9c6c5'
  primary: '#c9c6c5'
  on-primary: '#313030'
  primary-container: '#050505'
  on-primary-container: '#797777'
  inverse-primary: '#5f5e5e'
  secondary: '#c6c6c7'
  on-secondary: '#2f3131'
  secondary-container: '#454747'
  on-secondary-container: '#b4b5b5'
  tertiary: '#adc6ff'
  on-tertiary: '#002e6a'
  tertiary-container: '#000516'
  on-tertiary-container: '#2674e7'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c9c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474646'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c7'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#454747'
  tertiary-fixed: '#d8e2ff'
  tertiary-fixed-dim: '#adc6ff'
  on-tertiary-fixed: '#001a42'
  on-tertiary-fixed-variant: '#004395'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353535'
typography:
  display-xl:
    fontFamily: Geist
    fontSize: 80px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  display-lg:
    fontFamily: Geist
    fontSize: 56px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.03em
  headline-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.8'
    letterSpacing: 0em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: 0em
  label-md:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.0'
    letterSpacing: 0.05em
  mono-label:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '400'
    lineHeight: '1.0'
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1200px
  gutter: 32px
  margin-desktop: 64px
  margin-mobile: 24px
  section-gap: 160px
---

## Brand & Style
The design system is centered on a "Digital Atelier" philosophy—treating a personal portfolio as a high-end luxury product. The target audience includes design-forward recruiters, tech founders, and creative directors who value precision and technical mastery.

The aesthetic blends **Minimalism** with **Glassmorphism**, taking cues from high-performance developer tools and premium hardware interfaces. The emotional response should be one of quiet confidence: a dark, focused environment where content is framed by sophisticated light-play and depth. Motion should feel "magnetic" and intentional, emphasizing a sense of high-end craftsmanship.

## Colors
This design system utilizes a high-contrast monochromatic base with a singular technical accent.
- **Base:** The deep black (#050505) creates infinite depth, allowing glass elements to "float."
- **Typography:** An off-white (#F8F8F8) is used to prevent the harsh vibration of pure white while maintaining maximum readability.
- **Accent:** The electric blue (#3B82F6) is reserved for interaction cues, status indicators, and subtle glowing gradients.
- **Glass Surfaces:** Semi-transparent layers use 40-60% opacity of the neutral shade with a 20px-40px backdrop blur.

## Typography
Typography is the primary vehicle for luxury in this system. Headlines utilize **Geist** for its technical, geometric precision, while body text relies on **Inter** for its neutral, highly legible character. 

Key principles:
- **Generous Leading:** Body text uses a 1.8x line height to create a relaxed, editorial reading experience.
- **Tight Display Spacing:** Large headings use negative letter-spacing to feel like a cohesive visual unit.
- **Micro-Labels:** Use the Mono-label style for metadata, dates, and technical specs to reinforce the "engineered" aesthetic.

## Layout & Spacing
The layout follows a **Fixed Grid** approach for desktop to maintain a centered, cinematic focus, transitioning to a flexible fluid model for smaller viewports.

- **Vertical Rhythm:** A strict 8px-based system is used for internal component spacing. Section gaps are intentionally large (160px+) to provide visual "breathing room" between projects and experiences.
- **Grid:** A 12-column grid is used for desktop. For project showcases, consider "offset" layouts where images span 8 columns and descriptions span 3, creating dynamic asymmetrical balance.
- **Breakpoints:** Mobile (<768px), Tablet (768px-1024px), Desktop (>1024px).

## Elevation & Depth
Depth is created through **Glassmorphism** and light-source simulation rather than traditional shadows.

1.  **Level 0 (Background):** Solid #050505.
2.  **Level 1 (Surface):** Glass cards with a 1px "inner-glow" border. The border should be a linear gradient: `top-left: rgba(255,255,255,0.1)` to `bottom-right: rgba(255,255,255,0.02)`.
3.  **Level 2 (Interaction):** Hover states trigger a subtle blue radial glow (`#3B82F6` at 10% opacity) behind the glass surface, as if a light is shining through the material.
4.  **Blur:** Use `backdrop-filter: blur(24px)` for all elevated surfaces to maintain legibility over background content.

## Shapes
The shape language is "Soft-Tech." While the grid is rigid, the elements are softened to feel approachable and modern.

- **Standard Elements:** 0.5rem (8px) radius for input fields and small cards.
- **Large Containers:** 1rem (16px) radius for primary glass cards and project hero images.
- **Interactive Elements:** Buttons and tags use a pill-shape (full radius) to contrast against the structured grid.

## Components

### Glass Cards
The signature component. Must feature a 1px subtle border and backdrop blur. No heavy drop shadows; use a very faint, large-spread "ambient occlusion" shadow (`rgba(0,0,0,0.5)`) to ground them.

### Magnetic Buttons
Primary buttons feature a solid white background with black text. On hover, the button should subtly "stick" to the cursor (Magnetic effect) and the background should transition to the accent blue with a white glow.

### Timeline items
For experience and education, use a vertical "trace" line (1px wide, 10% white). The active node should be a 4px solid blue dot with a pulsing 12px outer glow.

### Skill Progress Indicators
Instead of standard bars, use "Segmented Meters"—small 1px wide vertical dashes. Active dashes are highlighted in blue; inactive ones remain at 10% opacity white.

### Interactive Tags/Chips
Small, pill-shaped glass elements with a 12px font size. On hover, the border color changes from white-alpha to the accent blue.

### Input Fields
Minimalist bottom-border only fields. On focus, the bottom border glows blue, and a subtle radial gradient appears behind the text area.