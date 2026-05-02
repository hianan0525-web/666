---
name: Hongdae Exit 1
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#603e39'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f1f1f1'
  outline: '#956d67'
  outline-variant: '#ebbbb4'
  surface-tint: '#c00100'
  primary: '#bc0100'
  on-primary: '#ffffff'
  primary-container: '#eb0000'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb4a8'
  secondary: '#5f5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e2dfde'
  on-secondary-container: '#636262'
  tertiary: '#5a5c5c'
  on-tertiary: '#ffffff'
  tertiary-container: '#737575'
  on-tertiary-container: '#fcfcfc'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a8'
  on-primary-fixed: '#410000'
  on-primary-fixed-variant: '#930100'
  secondary-fixed: '#e5e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1c1b1b'
  on-secondary-fixed-variant: '#474746'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  headline-xl:
    fontFamily: Epilogue
    fontSize: 64px
    fontWeight: '900'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Epilogue
    fontSize: 40px
    fontWeight: '800'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Epilogue
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Work Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Work Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Space Grotesk
    fontSize: 14px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: 0.1em
  traditional-chinese-display:
    fontFamily: Noto Sans TC
    fontSize: 48px
    fontWeight: '900'
    lineHeight: '1.2'
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 48px
  xxl: 80px
  gutter: 20px
  margin: 24px
---

## Brand & Style

The design system captures the raw, high-energy pulse of Seoul’s Hongdae district. The brand personality is aggressive, urban, and uncompromisingly modern, designed to appeal to a demographic that values street culture and culinary authenticity.

The aesthetic follows a **Neo-Brutalist** direction. It utilizes heavy borders, high-contrast intersections, and intentional "industrial" layout choices that mimic street signage and subway wayfinding. The emotional response is one of excitement and immediacy—mimicking the feeling of stepping out of a crowded subway station into a vibrant nightlife district. Layouts are clean but utilize "over-scaled" elements to maintain a strong street presence.

## Colors

This design system utilizes a high-impact, limited palette to reinforce the urban street aesthetic. 

- **Primary Red (#FF0000):** Used for critical calls to action, branding elements, and decorative "warning" stripes. It represents the energy of spicy Korean cuisine and neon street signs.
- **Dark Gray (#1A1A1A):** The grounding force. Used for heavy borders, typography, and backgrounds where high contrast is required. It is not pure black, allowing for subtle depth.
- **White (#FFFFFF):** Used for clean negative space and primary surface backgrounds to ensure the layout remains "designed" and readable rather than cluttered.
- **Neutral (#F4F4F4):** Used for secondary surfaces and subtle "concrete" textures to break up the flat white.

## Typography

The typography strategy is built on a hierarchy of "Impact vs. Utility." 

For English text, **Epilogue** provides a chunky, editorial feel for headlines. **Space Grotesk** is used for technical "subway-style" labels, providing a futuristic, geometric edge. **Work Sans** ensures body copy remains legible and grounded.

**Traditional Chinese Typography:** Use a heavy weight Sans-Serif (Heiti style) for headlines to match the weight of the street aesthetic. Large-scale Chinese characters should be treated as graphic elements, often overlapping or tucked into grid corners.

## Layout & Spacing

The layout uses a **fixed 12-column grid** for desktop and a **4-column grid** for mobile. The spacing rhythm is strictly based on a 4px baseline.

Instead of traditional margins, the design system employs "Structural Framing." Thick Dark Gray borders (2px to 4px) often define the outer edges of the content area. Elements should feel "packed" but organized. Use heavy vertical gutters to separate menu categories, mimicking the dense signage of Hongdae.

## Elevation & Depth

This design system rejects soft shadows and ambient blurs. Depth is achieved through **Bold Borders** and **Hard Offsets**.

- **Level 0:** Surface White.
- **Level 1:** Elements with a 2px solid Dark Gray border.
- **Level 2 (Interactive):** Elements with a 4px solid Dark Gray "drop-shadow" (a hard, non-blurred offset rectangle in Primary Red or Dark Gray).
- **Z-Index Overlays:** High-contrast Primary Red banners that appear to "tape" over the content, used for announcements or "Sold Out" status.

## Shapes

The shape language is **Sharp (0)**. 

To maintain the Brutalist street aesthetic, all buttons, input fields, and containers must have 0px corner radii. Circles are permitted only for specific functional icons or "Subway Exit" badges to provide a necessary visual break from the rigid rectangular grid.

## Components

- **Buttons:** Rectangular with a 2px Dark Gray border. On hover, the button should shift 4px up and left, revealing a solid Primary Red hard shadow underneath. Text is uppercase Space Grotesk.
- **Chips:** Small, sharp-edged boxes with a Primary Red background and White text. Used for dietary labels (e.g., "SPICY", "VEGAN").
- **Lists:** Menu items are separated by heavy 1px horizontal lines. Prices are emphasized in Bold Epilogue.
- **Input Fields:** Thick bottom-border only (2px Dark Gray). Focus state turns the border Primary Red.
- **Cards:** White background with a 2px Dark Gray border. The "Header" of the card is a solid Primary Red block with White text.
- **Subway Exit Badge:** A signature component for the brand name "宏大1號出口". A solid Dark Gray square with a yellow or white circle inside, containing the number "1", mimicking Seoul's subway signage.
- **Caution Strips:** A repeating pattern of diagonal Red and Dark Gray stripes used as a divider or section break.