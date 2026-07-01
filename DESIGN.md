---
name: Constructo Pro
colors:
  surface: '#f8f9ff'
  surface-dim: '#d0dbed'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e6eeff'
  surface-container-high: '#dee9fc'
  surface-container-highest: '#d9e3f6'
  on-surface: '#121c2a'
  on-surface-variant: '#554336'
  inverse-surface: '#27313f'
  inverse-on-surface: '#eaf1ff'
  outline: '#887364'
  outline-variant: '#dbc2b0'
  surface-tint: '#914d00'
  primary: '#914d00'
  on-primary: '#ffffff'
  primary-container: '#f28c28'
  on-primary-container: '#5d2f00'
  inverse-primary: '#ffb77d'
  secondary: '#006a62'
  on-secondary: '#ffffff'
  secondary-container: '#81f3e5'
  on-secondary-container: '#006f66'
  tertiary: '#735c00'
  on-tertiary: '#ffffff'
  tertiary-container: '#c6a22a'
  on-tertiary-container: '#4a3900'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdcc3'
  primary-fixed-dim: '#ffb77d'
  on-primary-fixed: '#2f1500'
  on-primary-fixed-variant: '#6e3900'
  secondary-fixed: '#84f5e8'
  secondary-fixed-dim: '#66d9cc'
  on-secondary-fixed: '#00201d'
  on-secondary-fixed-variant: '#005049'
  tertiary-fixed: '#ffe088'
  tertiary-fixed-dim: '#e9c349'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#574500'
  background: '#f8f9ff'
  on-background: '#121c2a'
  surface-variant: '#d9e3f6'
  surface-light: '#F9FAFB'
  graphite: '#1F2937'
  gold-badge: '#D4AF37'
typography:
  headline-xl:
    fontFamily: Montserrat
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Montserrat
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Montserrat
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
  headline-md:
    fontFamily: Montserrat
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
  label-md:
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
  container-max: 1280px
  gutter: 24px
  margin-desktop: 48px
  margin-mobile: 20px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
  section-padding: 80px
---

## Brand & Style

This design system is built for a professional home renovation service, balancing the raw energy of construction with the refined elegance of modern interior design. The personality is **Reliable, Transparent, and Authoritative**, aimed at homeowners seeking quality and precision.

The design style follows a **Corporate / Modern** aesthetic with a focus on high-quality photography and structural clarity. It utilizes a spacious layout to convey transparency and "cleanliness," which are essential psychological triggers in the renovation industry. Subtle micro-interactions—such as smooth height transitions for accordions and gentle scaling on image hovers—provide a premium feel without detracting from the information-heavy content.

## Colors

The palette is anchored by **Construction Orange (#F28C28)**, used strategically for primary calls to action and key milestones in the renovation journey. This color evokes activity and industry. 

**Dark Charcoal (#1F2937)** is used for primary text and high-contrast background sections to ground the design in stability. A **Teal-Green (#25A599)** is retained from the reference material as a secondary accent for secondary buttons or trust indicators, providing a cool balance to the warm primary orange. **Subtle Gold** is reserved exclusively for "Trust Assets" like rating stars, certificates, and premium badges to signify value and excellence.

## Typography

The typography strategy uses **Montserrat** for headlines to project strength and architectural structure. The geometric nature of Montserrat complements the "construction" theme perfectly.

**Inter** is utilized for body copy and UI labels to ensure maximum legibility and a modern, technical feel. It is set with generous line heights to facilitate comfortable reading of project descriptions and service details. Labels and small metadata should use increased letter spacing and a semi-bold weight for better scannability at smaller sizes.

## Layout & Spacing

The design system employs a **fixed grid** model for desktop to ensure content remains focused and readable. The system is built on an 8px base unit, creating a consistent rhythm across all components.

- **Desktop:** 12-column grid with a 1280px max-width, 24px gutters, and 48px outer margins.
- **Tablet:** 8-column grid with 24px gutters and 32px outer margins.
- **Mobile:** 4-column grid with 16px gutters and 20px outer margins.

Vertical rhythm is maintained through standardized section padding (80px on desktop), allowing the "Modern Interiors" photography to breathe and feel like an open, renovated space.

## Elevation & Depth

To create a professional and "high-end" feel, the system uses **Ambient Shadows** and **Tonal Layers** rather than flat borders. 

- **Level 1 (Cards/Inputs):** Subtle, 4px blur shadows with low opacity (10%) tinted with the Charcoal color.
- **Level 2 (Hover states/Modals):** More pronounced 12px blur shadows to simulate the element lifting toward the user.
- **Sectioning:** Use Alternating backgrounds between Clean White (#FFFFFF) and Light Gray (#F9FAFB) to define content blocks without the need for heavy horizontal rules.

## Shapes

The design system uses a **Rounded** shape language (Level 2). This choice balances the hard edges often associated with construction sites with the comfort and approachability of a finished home. 

Standard components like buttons and form fields use a 0.5rem (8px) radius. Larger containers, such as project gallery cards or hero image containers, should use the `rounded-lg` (1rem / 16px) or `rounded-xl` (1.5rem / 24px) settings to soften the overall visual impact of high-contrast imagery.

## Components

### Buttons
Primary buttons use the Construction Orange background with white text, featuring a subtle scale-up micro-animation on hover. Secondary buttons use an outline style with the Teal-Green color to provide a clear hierarchy.

### Cards
Project and Service cards use the Level 1 shadow and `rounded-lg` corners. Content should be padded with `stack-lg` (32px) to ensure a premium feel. Images in cards should have a subtle zoom-in effect on hover to engage the user.

### Input Fields
Fields are designed with a Light Gray background and a 1px border that shifts to Primary Orange on focus. Labels sit clearly above the field in `label-md` style.

### Trust Indicators (Stars & Badges)
Star ratings and quality badges must use the **Subtle Gold** color. These components should be grouped together near CTAs to reinforce credibility at the moment of decision-making.

### Interactive Gallary
A dedicated gallery component for "Before & After" comparisons is recommended, using a slider handle to allow users to physically reveal the transformation—aligning with the brand's focus on results.