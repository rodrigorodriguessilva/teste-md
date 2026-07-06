---
name: Lumina Learning
colors:
  surface: '#0f0b3c'
  surface-dim: '#0f0b3c'
  surface-bright: '#363364'
  surface-container-lowest: '#0a0538'
  surface-container-low: '#181445'
  surface-container: '#1c1949'
  surface-container-high: '#262454'
  surface-container-highest: '#312f5f'
  on-surface: '#e3dfff'
  on-surface-variant: '#c7c4d7'
  inverse-surface: '#e3dfff'
  inverse-on-surface: '#2d2a5b'
  outline: '#908fa0'
  outline-variant: '#464554'
  surface-tint: '#c0c1ff'
  primary: '#c0c1ff'
  on-primary: '#1000a9'
  primary-container: '#8083ff'
  on-primary-container: '#0d0096'
  inverse-primary: '#494bd6'
  secondary: '#4cd7f6'
  on-secondary: '#003640'
  secondary-container: '#03b5d3'
  on-secondary-container: '#00424e'
  tertiary: '#91db2a'
  on-tertiary: '#1f3700'
  tertiary-container: '#65a100'
  on-tertiary-container: '#1a2f00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e1e0ff'
  primary-fixed-dim: '#c0c1ff'
  on-primary-fixed: '#07006c'
  on-primary-fixed-variant: '#2f2ebe'
  secondary-fixed: '#acedff'
  secondary-fixed-dim: '#4cd7f6'
  on-secondary-fixed: '#001f26'
  on-secondary-fixed-variant: '#004e5c'
  tertiary-fixed: '#acf847'
  tertiary-fixed-dim: '#91db2a'
  on-tertiary-fixed: '#102000'
  on-tertiary-fixed-variant: '#304f00'
  background: '#0f0b3c'
  on-background: '#e3dfff'
  surface-variant: '#312f5f'
typography:
  display-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '800'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '700'
    lineHeight: '1.2'
  headline-lg-mobile:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '700'
    lineHeight: '1.2'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Space Grotesk
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1.0'
    letterSpacing: 0.1em
  stats-number:
    fontFamily: Space Grotesk
    fontSize: 20px
    fontWeight: '700'
    lineHeight: '1.0'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1280px
---

## Brand & Style

This design system is built for a high-energy, tech-forward educational environment. The personality is **Curious, Energetic, and Gamified**, aiming to transform academic rigor into a compelling digital adventure. 

The visual style is a hybrid of **Modern Glassmorphism** and **High-Contrast Bold**. It utilizes deep, immersive backgrounds to create a "digital universe" feel, while UI elements appear as translucent, glowing glass panes that float above the base layer. The interface prioritizes tactile feedback and visual rewards to maintain student engagement, ensuring that while the environment feels like a game, the information density remains high and professional.

## Colors

The palette is anchored in a deep, nocturnal foundation to reduce eye strain during long study sessions and to make accent colors "pop."

- **Base (Neutral):** A deep Indigo-Black (`#1E1B4B`) serves as the canvas.
- **Primary:** Electric Indigo (`#6366F1`) for core interactive elements and progress tracking.
- **Secondary:** Neon Cyan (`#06B6D4`) for highlights, futuristic accents, and secondary actions.
- **Success (Tertiary):** Lime Green (`#84CC16`) strictly reserved for "Correct" states, achievement unlocks, and completion.
- **Error:** Coral Red (`#F43F5E`) for incorrect answers and critical alerts.

Glass layers should use a semi-transparent white (`rgba(255, 255, 255, 0.08)`) with a high-intensity backdrop blur (20px) to maintain legibility against the dark background.

## Typography

Typography balances the friendly, rounded nature of **Plus Jakarta Sans** for readability with the technical, geometric edge of **Space Grotesk** for data and "gamified" metadata.

- **Headlines:** Use Bold and Extra Bold weights to create a strong hierarchy. Large display sizes should have tight letter spacing for a punchy, modern look.
- **Body:** Kept clean and open. Ensure line heights are generous (1.6) to facilitate reading comprehension in an educational context.
- **Labels & Stats:** Space Grotesk is used for score counters, timers, and category labels to reinforce the "tech-forward" and precise nature of the platform.

## Layout & Spacing

The design system utilizes a **Fluid Grid** with generous safe zones to allow the "floating" glass elements room to breathe.

- **Desktop:** 12-column grid with 24px gutters and 80px side margins.
- **Tablet:** 8-column grid with 16px gutters and 40px side margins.
- **Mobile:** 4-column grid with 16px gutters and 20px side margins.

Spacing follows an 8px base unit. Card containers and modal windows should use `lg` (48px) padding on desktop to maintain a premium, spacious feel. Elements like lesson chips and buttons use `sm` (12px) to `md` (24px) spacing for a compact, clickable appearance.

## Elevation & Depth

Depth is achieved through **Glassmorphism** rather than traditional shadows. This system uses three distinct tiers of elevation:

1.  **Level 0 (Background):** Deep indigo gradient `#1E1B4B` to `#0F0C29`.
2.  **Level 1 (Surface):** Glass panes with 8% opacity white fill, 1px white border at 10% opacity, and 20px backdrop blur. This is used for main content cards.
3.  **Level 2 (Interactive):** Active buttons and hovered elements use a subtle inner glow (Primary color at 20% opacity) and an outer "aura" shadow—a low-opacity, high-spread colored blur matching the element's primary color.

Transitions between levels should be smooth (200ms) with a "spring" easing to feel playful and responsive.

## Shapes

The shape language is **Rounded**, avoiding sharp corners to maintain a friendly and safe environment for students.

- **Standard Radius:** 0.5rem (8px) for buttons and inputs.
- **Large Radius:** 1rem (16px) for main content cards and modules.
- **Extra Large Radius:** 1.5rem (24px) for prominent feature banners or hero containers.
- **Pill Shape:** Used exclusively for tags, chips (e.g., "Level 1", "Science"), and progress bars to create a soft, approachable aesthetic.

## Components

### Buttons
Primary buttons are vibrant Indigo gradients with white text. Secondary buttons use the "Glass" style with a Cyan border. All buttons should have a "depress" animation (scale 0.96) on click to feel tactile.

### Chips & Tags
Small pill-shaped elements using Space Grotesk. They should have a subtle glowing border when they represent an active status (e.g., "Active Quest").

### Lists & Cards
Cards are the primary container. They must feature a thin 1px semi-transparent border to define their edges against the dark background. Lists within cards should use Dividers with 5% opacity white.

### Input Fields
Inputs are "hollow" glass frames. On focus, the border should glow with the Secondary Cyan color and the background blur should increase slightly.

### Progress Bars
Progress bars are thick (12px+) with rounded ends. The "fill" should be a linear gradient (Primary to Secondary) and include a subtle "pulse" animation when progress is made.

### Reward Feedback (Special Component)
When a student answers correctly, a "Victory Spark" component triggers: a brief Lime Green radial glow behind the card and a floating icon animation using the "Correct" Lime Green color.