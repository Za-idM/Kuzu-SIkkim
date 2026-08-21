---
name: Sacred Digital Heritage
colors:
  surface: '#0b1326'
  surface-dim: '#0b1326'
  surface-bright: '#31394d'
  surface-container-lowest: '#060e20'
  surface-container-low: '#131b2e'
  surface-container: '#171f33'
  surface-container-high: '#222a3d'
  surface-container-highest: '#2d3449'
  on-surface: '#dae2fd'
  on-surface-variant: '#d8c3ad'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#a08e7a'
  outline-variant: '#534434'
  surface-tint: '#ffb95f'
  primary: '#ffc174'
  on-primary: '#472a00'
  primary-container: '#f59e0b'
  on-primary-container: '#613b00'
  inverse-primary: '#855300'
  secondary: '#ffb3ad'
  on-secondary: '#68000a'
  secondary-container: '#a40217'
  on-secondary-container: '#ffaea8'
  tertiary: '#8fd5ff'
  on-tertiary: '#00344a'
  tertiary-container: '#1abdff'
  on-tertiary-container: '#004966'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffddb8'
  primary-fixed-dim: '#ffb95f'
  on-primary-fixed: '#2a1700'
  on-primary-fixed-variant: '#653e00'
  secondary-fixed: '#ffdad7'
  secondary-fixed-dim: '#ffb3ad'
  on-secondary-fixed: '#410004'
  on-secondary-fixed-variant: '#930013'
  tertiary-fixed: '#c5e7ff'
  tertiary-fixed-dim: '#7fd0ff'
  on-tertiary-fixed: '#001e2d'
  on-tertiary-fixed-variant: '#004c6a'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
  accent-amber: '#f59e0b'
  accent-red: '#ef4444'
  accent-orange: '#f97316'
  status-success: '#10b981'
  status-info: '#3b82f6'
  glass-light: rgba(255, 255, 255, 0.8)
  glass-dark: rgba(30, 41, 59, 0.8)
typography:
  display-lg:
    fontFamily: Cinzel
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Cinzel
    fontSize: 32px
    fontWeight: '800'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Cinzel
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.3'
  headline-sm:
    fontFamily: Cinzel
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  subtitle-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.5'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  caption-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  container-max: 1200px
  gutter-page: 24px
  section-gap-lg: 80px
  section-gap-sm: 40px
  element-gap: 16px
  card-padding: 32px
---

## Brand & Style

The brand personality is **Spiritual, Reverent, and Tech-Forward**. It bridges the gap between ancient Himalayan heritage and modern exploration, evoking a sense of pilgrimage through a digital lens. The UI should feel like a premium gallery—immersive, calm, and prestigious—designed for tourists, researchers, and spiritual seekers.

The design style is **Modern Glassmorphism**. This approach uses semi-transparent surfaces, deep backdrop blurs, and layered depth to simulate "frosted glass" floating over an atmospheric, animated background. This high-end aesthetic is grounded by traditional typography, creating a "Cultural-Tech Fusion" that signals both historical authenticity and cutting-edge 3D/VR capabilities.

## Colors

The palette is anchored by a sacred **Amber-to-Red gradient** that represents spiritual energy and monastery culture. This gradient is strictly reserved for primary calls to action, active navigation states, and brand highlights.

The system uses a **Dark Mode** default to emphasize the luminous quality of the photography and 3D models. Backgrounds utilize a deep "Slate" scale to provide a neutral, sophisticated foundation. Glass surfaces adapt their opacity and blur based on the theme, ensuring content remains legible while maintaining the translucent aesthetic. Use vibrant status colors (Emerald and Blue) sparingly for secondary metadata such as category tags or architectural features.

## Typography

The typography system uses a high-contrast pairing: **Cinzel** (Serif) for branding and structural headings, and **Inter** (Sans-serif) for all functional UI and body copy. 

- **Cinzel** evokes stone-carved inscriptions and traditional manuscripts. It should be used for titles and brand marks. For a premium effect, apply a linear gradient mask (Amber to Red) to top-level headlines.
- **Inter** provides clarity for complex information like travel routes, 3D model data, and descriptions. 

On mobile, scale large display headings down significantly to maintain composition balance. Use medium and semibold weights in Inter for navigation pills and button labels to ensure readability against glass surfaces.

## Layout & Spacing

The design system employs a **Fluid Grid** model with a maximum content constraint of 1200px. It follows a strict 4px/8px rhythm to maintain mathematical harmony across all components.

- **Desktop:** Use generous section padding (80px) to allow the atmospheric background and glass containers "room to breathe." 
- **Mobile:** Reduce horizontal gutters to 16px and section gaps to 40px. 
- **Grids:** Use a 12-column system for content, reflowing to 1 column on mobile devices.
- **Navigation:** The header is fixed, requiring a top-padding offset on the body (typically 112px to 128px) to prevent content overlap.

## Elevation & Depth

Hierarchy is established through **Glassmorphism and Tonal Layering**. Surfaces do not use solid fills; instead, they use semi-transparent colors with a `backdrop-filter: blur(12px) to 20px`.

- **Primary Surfaces (Cards):** Use a subtle white border (10% opacity) and a diffused shadow (`0 25px 50px rgba(0,0,0,0.5)`). 
- **Navigation Capsule:** Employs a unique "recessed" effect using multiple inset shadows to create a physical tray appearance.
- **Interactive Elements:** Buttons and active states use a colored glow shadow (`rgba(239, 68, 68, 0.3)`) rather than a standard black shadow to emphasize the light-emitting quality of the brand colors.
- **Background:** A fixed background layer with low-opacity radial gradients and a slow "float" animation provides a sense of infinite space behind the UI.

## Shapes

The shape language is organic and soft, utilizing varying levels of roundedness to distinguish between containers and interactive elements. 

- **Primary Cards/Modals:** 24px (rounded-xl) to create a soft, welcoming frame for imagery.
- **Buttons/Inputs:** 12px to 16px (rounded-lg) for a modern, tactile feel.
- **Navigation/Pills:** Fully rounded (pill-shaped) to represent capsules of information. 

Borders should be kept thin (1px) and translucent to support the glass effect, except for focused inputs which utilize a 2px solid amber stroke.

## Components

- **Buttons:** Primary buttons (`btn-primary`) feature the Amber-to-Red gradient, white semibold text, and a colored glow shadow. On hover, they should lift (`-3px`) and the gradient should shift to a deeper orange/red.
- **Nav-Pills:** A hallmark of the system. These are capsule-shaped links inside a glass container. Active states use the primary gradient; inactive states use muted text that glows white on hover.
- **Cards:** Monastery and hotel cards must feature a `rounded-2xl` corner, glass background, and high-quality image header. Content should be padded at 24px.
- **Input Fields:** Use glass backgrounds with 10px blur. Icons should be placed on the left, with the icon color matching the `--muted` token until focused.
- **Chips/Tags:** Used for monastery categories. These use small font sizes (12px) and specific status colors (e.g., Green for Landscape, Blue for Monastic Life) with a low-opacity background fill.
- **Theme Toggle:** A prominent pill-shaped toggle at the top right, utilizing moon/sun iconography and a 0.3s transition for the global theme swap.