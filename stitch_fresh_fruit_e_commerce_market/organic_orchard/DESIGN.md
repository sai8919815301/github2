---
name: Organic Orchard
colors:
  surface: '#f9f9f8'
  surface-dim: '#d9dad9'
  surface-bright: '#f9f9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f3'
  surface-container: '#edeeed'
  surface-container-high: '#e7e8e7'
  surface-container-highest: '#e1e3e2'
  on-surface: '#191c1c'
  on-surface-variant: '#404943'
  inverse-surface: '#2e3131'
  inverse-on-surface: '#f0f1f0'
  outline: '#707973'
  outline-variant: '#bfc9c1'
  surface-tint: '#2c694e'
  primary: '#0f5238'
  on-primary: '#ffffff'
  primary-container: '#2d6a4f'
  on-primary-container: '#a8e7c5'
  inverse-primary: '#95d4b3'
  secondary: '#7d5800'
  on-secondary: '#ffffff'
  secondary-container: '#ffb702'
  on-secondary-container: '#6b4b00'
  tertiary: '#95000d'
  on-tertiary: '#ffffff'
  tertiary-container: '#be121a'
  on-tertiary-container: '#ffcec9'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#b1f0ce'
  primary-fixed-dim: '#95d4b3'
  on-primary-fixed: '#002114'
  on-primary-fixed-variant: '#0e5138'
  secondary-fixed: '#ffdea9'
  secondary-fixed-dim: '#ffba27'
  on-secondary-fixed: '#271900'
  on-secondary-fixed-variant: '#5e4100'
  tertiary-fixed: '#ffdad6'
  tertiary-fixed-dim: '#ffb4ab'
  on-tertiary-fixed: '#410002'
  on-tertiary-fixed-variant: '#93000d'
  background: '#f9f9f8'
  on-background: '#191c1c'
  surface-variant: '#e1e3e2'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: Be Vietnam Pro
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
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-desktop: 64px
  margin-mobile: 20px
---

## Brand & Style
The design system is centered on the concept of "Digital Freshness." It aims to evoke the sensory experience of an upscale, sun-drenched farmer's market. The target audience includes health-conscious consumers and culinary enthusiasts who value quality and provenance.

The design style is a hybrid of **Minimalism** and **Modern Corporate**, utilizing heavy whitespace to let product photography breathe, paired with vibrant, organic accents. The UI should feel airy, optimistic, and highly professional to build trust in food safety and delivery reliability. High-resolution imagery of produce is the primary visual driver, while the interface remains an unobtrusive, clean framework.

## Colors
The palette is derived from nature's peak ripeness.
- **Primary (Leaf Green):** Used for navigation, primary actions, and "in-stock" indicators. It represents growth and health.
- **Secondary (Sun Glow):** An accent for promotions, ratings, and highlighting freshness tags. It adds warmth and energy.
- **Tertiary (Juicy Red):** Reserved for seasonal sales, "hot" deals, and critical alerts. It stimulates appetite and urgency.
- **Neutral (Parchment):** A soft, off-white background color that reduces eye strain compared to pure white and reinforces the organic feel.
- **Success/Warning/Error:** Utilize the primary, secondary, and tertiary colors respectively to maintain a tight, thematic brand loop.

## Typography
The typography strategy prioritizes legibility and a welcoming character. 
- **Headlines:** Use **Plus Jakarta Sans** for its modern, soft curves and optimistic feel. Bold weights are used for product names and category headers to establish a clear hierarchy.
- **Body & UI:** Use **Be Vietnam Pro** for all long-form text and interface elements. Its contemporary grotesque style is highly readable at small sizes, making it ideal for ingredient lists and shipping details.
- **Scaling:** On mobile devices, display type scales down significantly to ensure product names do not wrap excessively, maintaining the clean vertical rhythm of the store.

## Layout & Spacing
This design system utilizes a **12-column fluid grid** for desktop and a **4-column grid** for mobile. 
- **Rhythm:** An 8px base unit drives all spacing decisions. Large sections (like product galleries) should use 64px or 80px vertical padding to emphasize the premium nature of the brand.
- **Product Grids:** Use a generous 24px gutter to prevent the interface from feeling cluttered. On mobile, transition to a single or dual-column list depending on image aspect ratios.
- **Safe Areas:** Maintain a minimum 20px margin on mobile devices to ensure touch targets for navigation aren't cramped against the screen edge.

## Elevation & Depth
Depth is created through **Ambient Shadows** and tonal layering rather than harsh borders.
- **Surface Z-0:** The neutral background (#F8F9F8).
- **Surface Z-1 (Cards):** Pure white background with a very soft, diffused shadow (0px 4px 20px, 5% opacity of the primary color) to give a "floating" effect.
- **Interactions:** Upon hover, cards should slightly lift (increase shadow spread) to provide tactile feedback.
- **Overlays:** Modals and drawers use a high-blur backdrop (20px) to maintain focus on the task while keeping the "airy" feel of the shop visible underneath.

## Shapes
The shape language is consistently **Rounded**. 
- **Standard Elements:** Buttons, input fields, and small cards use a 0.5rem (8px) radius.
- **Product Hero Cards:** Use the `rounded-xl` (1.5rem/24px) setting to create a friendly, organic frame for fruit photography.
- **Iconography:** Use rounded-end caps and joined corners. Avoid sharp 90-degree angles to maintain the "soft" brand personality.

## Components
- **Buttons:** Primary buttons are solid Leaf Green with white text. Secondary buttons use a Leaf Green outline with a subtle Sun Glow hover state.
- **Product Cards:** Must feature a large image area, a "Quick Add" floating (+) button in the bottom right corner, and a small badge in the top left for "Organic" or "Local" tags.
- **Chips:** Used for dietary filters (e.g., "Vegan," "Non-GMO"). These should have a light tinted background of the primary color and dark green text.
- **Input Fields:** Use a white background with a 1px soft gray border. On focus, the border transitions to a 2px Leaf Green stroke.
- **Freshness Indicator:** A custom component—a small circular progress ring or "leaf icon" scale—that visually represents how recently the item was harvested.
- **Quantity Pickers:** A rounded, horizontal pill-shaped component with large +/- touch targets for easy mobile shopping.