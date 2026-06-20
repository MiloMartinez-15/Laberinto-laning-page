---
name: AstroMaze System
colors:
  surface: '#30000f'
  surface-dim: '#30000f'
  surface-bright: '#681e33'
  surface-container-lowest: '#26000b'
  surface-container-low: '#3f0017'
  surface-container: '#46021a'
  surface-container-high: '#540d25'
  surface-container-highest: '#62192f'
  on-surface: '#ffd9df'
  on-surface-variant: '#ebbbb4'
  inverse-surface: '#ffd9df'
  inverse-on-surface: '#5d142b'
  outline: '#b18780'
  outline-variant: '#603e39'
  surface-tint: '#ffb4a8'
  primary: '#ffb4a8'
  on-primary: '#680100'
  primary-container: '#ff5540'
  on-primary-container: '#5c0100'
  inverse-primary: '#c00400'
  secondary: '#ffb59d'
  on-secondary: '#5d1800'
  secondary-container: '#cd4101'
  on-secondary-container: '#fff7f4'
  tertiary: '#ffb4a5'
  on-tertiary: '#650b00'
  tertiary-container: '#ff5636'
  on-tertiary-container: '#580900'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad4'
  primary-fixed-dim: '#ffb4a8'
  on-primary-fixed: '#410100'
  on-primary-fixed-variant: '#930300'
  secondary-fixed: '#ffdbd0'
  secondary-fixed-dim: '#ffb59d'
  on-secondary-fixed: '#390c00'
  on-secondary-fixed-variant: '#832600'
  tertiary-fixed: '#ffdad3'
  tertiary-fixed-dim: '#ffb4a5'
  on-tertiary-fixed: '#3e0400'
  on-tertiary-fixed-variant: '#8e1400'
  background: '#30000f'
  on-background: '#ffd9df'
  surface-variant: '#62192f'
typography:
  headline-xl:
    fontFamily: Anybody
    fontSize: 64px
    fontWeight: '800'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Anybody
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: 0.05em
  headline-lg-mobile:
    fontFamily: Anybody
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 36px
  body-md:
    fontFamily: JetBrains Mono
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
spacing:
  unit: 4px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 32px
  maze-cell: 40px
---

## Brand & Style

The design system for this space-themed maze game is rooted in a **Retro-Futuristic Brutalist** aesthetic. It captures the tension and high-stakes atmosphere of navigating a ship through hazardous cosmic corridors. The brand personality is intense, technical, and nostalgic, evoking the "low-fi/high-tech" feel of 1970s science fiction and arcade classics.

The visual direction prioritizes:
- **Raw Technicality:** Heavy borders and visible "mechanical" joints.
- **Urgency:** A high-contrast palette that signals danger and heat.
- **Pixel Precision:** Geometric rigidity inspired by early digital displays.

## Colors

The color palette is derived from intense combustion and deep space shadows. 

- **Primary (#FF0600):** Used for critical UI elements, warnings, and active states. It represents the "Heat" of the engines.
- **Secondary/Tertiary:** Provide depth to gradients and button states, mimicking the glow of a cockpit console.
- **Background:** The neutral base is a deep, near-black maroon (#420018), providing a richer, more atmospheric foundation than pure black.
- **Accents:** Deep brown (#6C3100) is used for structural frames and less critical interactive containers.

## Typography

The typography strategy pairs expressive, variable-width impact with technical precision.

- **Headlines:** Use **Anybody** (Extra Bold). Its blocky, aggressive character feels like a digital readout or a heavy ship insignia. Use all-caps for main headers to maximize the "Arcade" impact.
- **Technical/Body:** Use **JetBrains Mono**. As a monospaced font, it reinforces the "computer terminal" aesthetic, providing excellent legibility for gameplay stats, coordinates, and system messages.

## Layout & Spacing

This design system utilizes a **Fixed Grid** model based on 4px increments, mirroring a pixel-perfect canvas.

- **Game View:** The maze occupies a central fixed container with tight, 4px gaps between "walls" to maintain a claustrophobic, high-tension feel.
- **UI HUD:** Overlays are docked to the corners with minimal margins (16px), ensuring the player's focus remains on the central action.
- **Reflow:** On mobile, the UI stacks vertically, placing the "Navigation Controls" at the bottom thumb-zone, with the maze scaling proportionally to fit the screen width.

## Elevation & Depth

Hierarchy is established through **Bold Borders** and **Tonal Layers** rather than soft shadows.

- **Surface Levels:** Lower levels use the base neutral maroon. Floating panels use the accent brown with a 2px solid primary red border.
- **Interactive Depth:** Buttons do not "float" with shadows; they "click" using a neomorphic-brutalist hybrid: a 4px offset solid border (bottom/right) that disappears on press, simulating a physical mechanical switch.
- **Glow Effects:** Use `box-shadow` only for "Active" or "Danger" states—a sharp, non-blurred 4px spread of the primary red to simulate an emitting light from a console.

## Shapes

The shape language is strictly **Sharp (0px)**. 

To reflect the pixel-art spaceship and the harsh environment of a maze, all UI elements—including buttons, containers, and progress bars—must feature 90-degree angles. This reinforces the rigid, industrial nature of space hardware. Diagonal "cut corners" (45-degree chamfers) are permitted for decorative frames to mimic sci-fi hull plating.

## Components

### Buttons
- **Primary:** Solid Primary Red background, JetBrains Mono (Bold) text in Neutral Maroon. 4px solid "drop-shadow" border in Secondary Orange.
- **Secondary:** Transparent background, 2px Primary Red border, Primary Red text.

### HUD Gauges (Fuel/Time)
- **Style:** Linear progress bars using segmented blocks (pixel-style) instead of a smooth fill.
- **Color:** Shifts from Secondary Orange to Primary Red as the value depletes.

### Cards & Panels
- **Container:** Dark Brown background (#6C3100) with a 1px interior Primary Red stroke. 
- **Header:** A contrasting bar of Primary Red at the top of the card with Label-style text.

### Interactive Elements
- **Checkboxes:** Square, sharp-edged boxes. When checked, they fill with a pixelated "X" or solid block.
- **Inputs:** Deep Maroon background with a solid 2px Brown border. Cursor should be a solid blinking block.