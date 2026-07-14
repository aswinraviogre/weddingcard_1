---
name: Crystalline Elegance
colors:
  surface: '#fcf9f4'
  surface-dim: '#dcdad5'
  surface-bright: '#fcf9f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f6f3ee'
  surface-container: '#f0ede9'
  surface-container-high: '#ebe8e3'
  surface-container-highest: '#e5e2dd'
  on-surface: '#1c1c19'
  on-surface-variant: '#42474f'
  inverse-surface: '#31302d'
  inverse-on-surface: '#f3f0eb'
  outline: '#727780'
  outline-variant: '#c2c7d1'
  surface-tint: '#2f6195'
  primary: '#003d6d'
  on-primary: '#ffffff'
  primary-container: '#215589'
  on-primary-container: '#a2caff'
  inverse-primary: '#a1c9ff'
  secondary: '#735c00'
  on-secondary: '#ffffff'
  secondary-container: '#fed65b'
  on-secondary-container: '#745c00'
  tertiary: '#323d48'
  on-tertiary: '#ffffff'
  tertiary-container: '#495460'
  on-tertiary-container: '#bdc8d6'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d2e4ff'
  primary-fixed-dim: '#a1c9ff'
  on-primary-fixed: '#001c37'
  on-primary-fixed-variant: '#0d487c'
  secondary-fixed: '#ffe088'
  secondary-fixed-dim: '#e9c349'
  on-secondary-fixed: '#241a00'
  on-secondary-fixed-variant: '#574500'
  tertiary-fixed: '#d8e4f2'
  tertiary-fixed-dim: '#bcc8d6'
  on-tertiary-fixed: '#121d27'
  on-tertiary-fixed-variant: '#3d4853'
  background: '#fcf9f4'
  on-background: '#1c1c19'
  surface-variant: '#e5e2dd'
  gold-leaf: '#D4AF37'
  deep-navy: '#2F3A45'
  crystal-blue: '#215589'
  warm-parchment: '#FBF8F3'
  accent-rose: '#FB3570'
typography:
  display-lg:
    fontFamily: EB Garamond
    fontSize: 48px
    fontWeight: '500'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: EB Garamond
    fontSize: 36px
    fontWeight: '500'
    lineHeight: 44px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: EB Garamond
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 40px
    letterSpacing: 0.05em
  headline-sm:
    fontFamily: EB Garamond
    fontSize: 24px
    fontWeight: '400'
    lineHeight: 32px
    letterSpacing: 0.08em
  body-lg:
    fontFamily: Source Sans 3
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Source Sans 3
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-caps:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.2em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1140px
  gutter: 24px
  margin-mobile: 20px
  section-padding: 80px
---

## Brand & Style

This design system is crafted for high-end wedding and event experiences, evoking a sense of timeless romance and premium exclusivity. The visual narrative centers on "Crystalline Floral"—merging the organic softness of watercolor blooms with the sharp, sophisticated precision of gold and deep indigo.

The design style is **Sophisticated Minimalism** with **Tactile/Skeuomorphic** accents. It utilizes heavy whitespace to suggest luxury, while incorporating "physical" metallic gold elements and translucent watercolor overlays. The emotional response is one of reverence, joy, and formal celebration. Every interaction should feel intentional and graceful, avoiding aggressive animations in favor of soft fades and subtle parallax effects that mimic the shifting light on crystal.

## Colors

The palette is anchored by **Deep Crystalline Blue**, a shade that provides depth and formal weight. **Gold Leaf** is used sparingly for highlights, borders, and calligraphic elements to signify premium quality. 

The background is never pure white; it utilizes **Warm Parchment** to provide a soft, tactile feel reminiscent of high-quality cotton paper. **Deep Navy** provides the necessary contrast for legible body text, while **Accent Rose** is reserved strictly for emotive micro-interactions or small romantic flourishes. Use gradients sparingly, primarily to simulate the metallic sheen of gold or the soft bleed of watercolor.

## Typography

Typography follows a strict hierarchy to maintain formality. 

- **Headlines:** Use **EB Garamond** in Gold or Deep Navy. It should feel literary and established. For the most important titles (names, dates), use expanded letter spacing to create an airy, editorial feel.
- **Body:** **Source Sans 3** provides a clean, neutral counterpoint to the ornate serif. It ensures information like addresses and schedules remain highly legible.
- **Labels:** **Hanken Grotesk** in all-caps is used for navigation and metadata, providing a modern, sharp edge to the classical aesthetic.

Avoid bold weights for serifs; lean into medium or regular weights to maintain a "fine-tip" calligraphic appearance.

## Layout & Spacing

The layout philosophy is based on a **Fixed Grid** with generous, intentional whitespace (often referred to as "luxury air"). 

- **Desktop:** A 12-column grid with wide margins. Elements should feel "placed" rather than "filled," often utilizing asymmetrical compositions to mimic a printed invitation.
- **Mobile:** A single-column flow with increased vertical padding between sections to prevent the UI from feeling cramped.
- **Rhythm:** Use an 8px base unit, but prioritize large section gaps (80px+) to signify transitions in the event narrative. Negative space is a functional element used to focus the eye on specific floral imagery or key information.

## Elevation & Depth

Depth is achieved through **Tonal Layering** and **Watercolor Translucency** rather than heavy shadows.

1.  **Base Layer:** The Warm Parchment background.
2.  **Decorative Layer:** Semi-transparent watercolor floral assets that sit behind or weave through content.
3.  **Surface Layer:** Content cards use a very subtle, low-opacity Deep Navy outline or a soft, tinted ambient shadow (e.g., 5% opacity Crystal Blue) to lift slightly off the page.
4.  **Interactive Layer:** Buttons and active elements feature a delicate "Gold Leaf" stroke that creates a physical, embossed feel.

Avoid high-elevation drop shadows. Depth should feel like layers of vellum paper.

## Shapes

The shape language is **Soft** and restrained. While floral elements provide organic curves, the functional UI (containers, buttons) utilizes subtle 4px corner radii to maintain a sense of formal structure. 

Interactive elements like "RSVP" buttons may occasionally use a **Pill-shape** to stand out, but structural containers (cards, image frames) should remain slightly softened rectangles. High-quality imagery should be framed with thin 1px gold borders to act as a "picture frame" for wedding photography.

## Components

- **Buttons:** Primary buttons are solid Crystal Blue with Gold Leaf text (all-caps). Secondary buttons are outlined in 1px Gold Leaf with a transparent background.
- **Inputs:** Form fields for RSVPs use a bottom-border-only style in Deep Navy, creating a "signed line" feel. Focus states transition the border to Gold.
- **Cards:** Used for event details (Ceremony, Reception). Cards feature a light-wash watercolor background and a thin gold border. They do not have shadows; they rely on the border to define space.
- **Chips/Labels:** Used for tags like "Dress Code" or "Registry." These should be simple text with 1px borders and high letter spacing.
- **Floral Dividers:** A bespoke component consisting of a thin gold horizontal rule with a centered crystalline floral icon. This is used to separate major story sections.
- **Image Frames:** Photos should always include a 16px internal margin between the image and its gold-bordered container, creating a "matted" look found in professional framing.