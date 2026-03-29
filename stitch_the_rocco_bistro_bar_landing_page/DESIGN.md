# Design System Document

## 1. Overview & Creative North Star

### Creative North Star: The Digital Sommelier
This design system is curated to evoke the intimate, high-end atmosphere of a dimly lit bistro. It moves away from the "utility-first" approach of standard web apps and toward a "Digital Sommelier" experience—sophisticated, guiding, and deeply atmospheric. 

To break the traditional grid, we lean into **Atmospheric Asymmetry**. By utilizing generous whitespace (Scale 16, 20, 24) and overlapping elements, we create a layout that feels like a physical gallery. We don't just present information; we stage it. Content is layered over textures, and typography acts as a visual anchor, creating a signature editorial look that mirrors the rustic-modern soul of the physical establishment.

---

## 2. Colors

The palette is built on a foundation of "Cinematic Noir"—deep, earthy charcoals and blacks that provide a canvas for the "Gilded Amber" highlights.

*   **Primary (Gilded Amber):** Use `primary` (`#f2ca50`) for interactive states and `primary_container` (`#d4af37`) for branding and decorative accents. This color mimics the warm, incandescent glow of bistro lighting.
*   **Neutral (Stone Grey):** Secondary text and labels use `secondary` (`#c7c6c6`) or `on_surface_variant` (`#d0c5af`) to maintain a muted, sophisticated hierarchy.

### The "No-Line" Rule
**Explicit Instruction:** Prohibit 1px solid borders for sectioning. Structural boundaries must be defined solely through background color shifts. For example, a `surface_container_low` section sitting against a `surface` background creates a soft transition that feels organic rather than clinical.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. Use the Material tiers to define importance:
*   **Base:** `surface` (`#131313`)
*   **Layer 1:** `surface_container_low` (`#1c1b1b`) for subtle content grouping.
*   **Layer 2:** `surface_container_highest` (`#353534`) for high-priority cards or "featured" items.
Nesting a `surface_container_highest` element inside a `surface_container_low` area creates a natural, tactile lift without the need for harsh lines.

### The "Glass & Gradient" Rule
To add visual "soul," use **Glassmorphism** for floating elements (like navigation bars or hovering price tags). Use semi-transparent surface colors with a `backdrop-blur` of 12px–20px. For main CTAs, apply a subtle linear gradient from `primary` to `primary_container` to give buttons a metallic, reflective quality.

---

## 3. Typography

The typography strategy pairs a high-contrast, modern serif with a crisp, functional sans-serif to create an editorial rhythm.

*   **Display & Headlines (Newsreader):** We use **Newsreader** (Display-lg to Headline-sm) to bring a high-contrast, modern serif feel. It is authoritative yet elegant.
*   **Body & UI (Inter):** **Inter** is used for all functional text (Body-lg to Label-sm). 
*   **The Premium Polish:** To elevate the "off-the-shelf" feel of Inter, apply **tighter tracking** (`letter-spacing: -0.01em` or `-0.02em`) for body text. This creates a denser, more sophisticated "ink-on-paper" look.
*   **Visual Hierarchy:** Large-scale Display typography should be used sparingly to anchor hero sections, while `label-md` in uppercase with wide tracking (0.1rem) should be used for category headers to create a "curated" feel.

---

## 4. Elevation & Depth

### The Layering Principle
Hierarchy is achieved through **Tonal Layering**. Instead of structural lines, we stack surface tiers. Place a `surface_container_lowest` element on a `surface_container_low` section to create a "recessed" effect, or a `surface_bright` element on `surface_dim` to suggest a "lit" focal point.

### Ambient Shadows
Shadows must be invisible but felt. When a floating effect is required:
*   **Blur:** 40px–60px.
*   **Opacity:** 4%–8%.
*   **Tint:** Use a tinted version of `on_surface` rather than pure black. This mimics natural ambient light occlusions found in dimly lit environments.

### The "Ghost Border" Fallback
If a border is required for accessibility, it must be a **Ghost Border**: use `outline_variant` at **15% opacity**. Never use 100% opaque, high-contrast borders.

### Signature Textures
Apply a subtle "Stone Grain" or "Dark Wood" overlay at 3% opacity to `surface` levels to break the flatness of digital screens. In hero sections, use soft-focus bokeh effects in the background to lead the eye toward the center of the "stage."

---

## 5. Components

### Buttons
*   **Primary:** Background: `primary_container` gradient; Text: `on_primary_container`. Shape: `md` (`0.375rem`).
*   **Secondary (Ghost):** No background; Border: Ghost Border (15% `outline_variant`); Text: `primary`.
*   **Tertiary:** No background; Text: `secondary` with a thin gold underline on hover.

### Cards & Lists
*   **Rule:** Forbid divider lines. Use vertical whitespace (Spacing Scale `8` or `10`) or subtle background shifts (`surface_container_low`) to separate content items.
*   **Menu Items:** Use `display-sm` for item names and `title-sm` (Inter) for prices, positioned with intentional asymmetry.

### Iconography
*   **Style:** Thin-line (0.5px to 1px weight).
*   **Color:** Always tinted with `primary` or `primary_fixed_dim`. 
*   **Context:** Icons should be treated as jewelry—small, gold, and minimal.

### Input Fields
*   **Styling:** "Bottom-line only" or "Soft Surface" (using `surface_container_highest`). Avoid the four-sided box. 
*   **Focus State:** The bottom line transitions to `primary` (Gilded Amber).

---

## 6. Do's and Don'ts

### Do
*   **Do** use extreme whitespace (Scale `20` and `24`) to separate major sections, creating a "gallery" feel.
*   **Do** use "Gilded Amber" (`#D4AF37`) for focal points like call-to-action buttons or highlighted menu items.
*   **Do** layer text over "Soft-Focus Bokeh" photography to create a sense of depth and mystery.

### Don't
*   **Don't** use pure white (`#FFFFFF`) for text. Use `on_background` (`#e5e2e1`) to maintain the "nocturne" mood.
*   **Don't** use standard shadows. If an element doesn't look like it's naturally sitting in a dimly lit room, the shadow is too heavy.
*   **Don't** use 1px solid borders to separate menu categories. Use a change in surface tone or a wide spacing gap.
*   **Don't** use standard "Full" roundedness for buttons; stick to `md` (`0.375rem`) to maintain a "rustic-modern" architectural sharpness.