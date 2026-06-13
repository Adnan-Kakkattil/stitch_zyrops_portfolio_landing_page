---
name: ZyrOps Design System
colors:
  surface: '#fcf8ff'
  surface-dim: '#dbd8e6'
  surface-bright: '#fcf8ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f2ff'
  surface-container: '#efecfa'
  surface-container-high: '#e9e6f4'
  surface-container-highest: '#e4e1ee'
  on-surface: '#1b1b24'
  on-surface-variant: '#4a4455'
  inverse-surface: '#302f3a'
  inverse-on-surface: '#f2effd'
  outline: '#7b7486'
  outline-variant: '#ccc3d7'
  surface-tint: '#7233df'
  primary: '#5300b9'
  on-primary: '#ffffff'
  primary-container: '#6c2bd9'
  on-primary-container: '#dac7ff'
  inverse-primary: '#d2bcff'
  secondary: '#8127cf'
  on-secondary: '#ffffff'
  secondary-container: '#9c48ea'
  on-secondary-container: '#fffbff'
  tertiary: '#3e3c6d'
  on-tertiary: '#ffffff'
  tertiary-container: '#565386'
  on-tertiary-container: '#cecaff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#eaddff'
  primary-fixed-dim: '#d2bcff'
  on-primary-fixed: '#25005a'
  on-primary-fixed-variant: '#5900c7'
  secondary-fixed: '#f0dbff'
  secondary-fixed-dim: '#ddb7ff'
  on-secondary-fixed: '#2c0051'
  on-secondary-fixed-variant: '#6900b3'
  tertiary-fixed: '#e3dfff'
  tertiary-fixed-dim: '#c4c1fb'
  on-tertiary-fixed: '#181445'
  on-tertiary-fixed-variant: '#444173'
  background: '#fcf8ff'
  on-background: '#1b1b24'
  surface-variant: '#e4e1ee'
  surface-subtle: '#F9FAFB'
  surface-border: '#E5E7EB'
  success-green: '#10B981'
  warning-amber: '#F59E0B'
  error-red: '#EF4444'
typography:
  display-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 30px
    fontWeight: '600'
    lineHeight: 38px
  headline-sm:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
  code-snippet:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 22px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 40px
  container-max: 1280px
---

## Brand & Style
The brand personality is rooted in high-performance DevOps and cloud infrastructure—it is **professional, innovative, and tech-focused**. It should feel like a sophisticated command center: efficient, powerful, yet incredibly clean.

The design system adopts a **Corporate / Modern** aesthetic with a **Minimalist** foundation. It prioritizes clarity and whitespace to handle complex data environments. To signal innovation, we utilize subtle technical accents: micro-gradients, precision hairlines, and a purposeful use of the brand’s vibrant purple to draw attention to critical actions. The UI avoids unnecessary decoration, favoring structural integrity and functional elegance.

## Colors
The palette is built around a high-energy **Primary Purple (#6C2BD9)** that symbolizes both the creativity of development and the stability of operations. 

- **Primary & Secondary:** Used for action states, progress indicators, and key brand moments. The secondary purple is reserved for accents and hover states to provide depth.
- **Backgrounds:** A "Clean White" approach uses `#FFFFFF` for primary surfaces, with `#F9FAFB` used to differentiate container backgrounds or sidebar areas.
- **Deep Navy/Black:** `#0B0B14` is used for high-contrast text and navigation elements, providing a grounded, professional anchor to the lighter interface.
- **Neutral Accents:** Soft grays are used for borders and dividers to maintain a "hairline" precision without cluttering the visual field.

## Typography
The typography strategy utilizes a trio of fonts to balance brand character with technical utility:
1. **Hanken Grotesk (Headlines):** A sharp, contemporary sans-serif that feels engineered and modern. It is used for all major headings to establish brand authority.
2. **Inter (Body):** The industry standard for readability in SaaS. It provides exceptional clarity for complex data and long-form technical documentation.
3. **JetBrains Mono (Labels/Technical):** Used for micro-copy, status labels, and code snippets to reinforce the "Ops" nature of the product.

Hierarchy is maintained through strict weight distribution. Headlines should use semi-bold or bold weights, while body text remains in regular or medium for optimal legibility against white backgrounds.

## Layout & Spacing
This design system utilizes a **Fixed Grid** philosophy for desktop to maintain a professional, organized structure, transitioning to a fluid model for mobile devices.

- **Grid:** A 12-column grid system is used for desktop layouts.
- **Rhythm:** An 8px linear scale (based on a 4px base unit) governs all padding and margins. 
- **Density:** The system leans towards a "Spacious" density to prevent technical cognitive overload. Significant white space is used between sections (64px+) to allow the user's eye to rest.
- **Breakpoints:**
  - **Mobile:** < 768px (Single column, 16px margins)
  - **Tablet:** 768px - 1024px (Reduced gutters, 2 column cards)
  - **Desktop:** > 1024px (Full 12-column grid, max-width 1280px)

## Elevation & Depth
To maintain a "Clean White" look, depth is communicated through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows.

- **Surfaces:** Use `#FFFFFF` for the base layer. Elements like cards or sidebars use a subtle `1px` border of `#E5E7EB`.
- **Active Elevation:** When an element requires focus (e.g., a modal or a floating dropdown), a very soft, ambient shadow is used: `0px 10px 15px -3px rgba(11, 11, 20, 0.05)`.
- **Interactive States:** Hovering over cards should result in a slight tint change to the border (shifting to the primary purple at 20% opacity) rather than a physical "lift."

## Shapes
The shape language is **Rounded**, mirroring the softened corners of the logo mark. This choice humanizes the technical nature of the tool.

- **Standard Elements:** Buttons and input fields use a `0.5rem (8px)` radius.
- **Large Containers:** Cards and modals use `1rem (16px)` to create a friendly, modern container feel.
- **Status Pills:** Badges and tags utilize a fully rounded (pill) shape to distinguish them from interactive buttons.

## Components
- **Buttons:** Primary buttons are solid `#6C2BD9` with white text. Secondary buttons use a "Ghost" style: a transparent background with a `#6C2BD9` border and text.
- **Input Fields:** Use a subtle `#F9FAFB` background with a `#E5E7EB` border. On focus, the border transitions to Primary Purple with a subtle outer glow (2px spread).
- **Cards:** White backgrounds with a `1px` border. Headers within cards should have a subtle bottom divider to separate metadata from content.
- **Chips/Badges:** Small, pill-shaped indicators using the `JetBrains Mono` font. Use low-saturation background tints (e.g., Success Green at 10% opacity) with high-saturation text for status indicators.
- **Progress Indicators:** Use the Primary-to-Secondary purple gradient to indicate active processes or system health, reflecting the "innovation" aspect of the brand.
- **Code Blocks:** Dark-themed containers (`#0B0B14`) to provide a high-contrast "pro" environment for terminal outputs and scripts.