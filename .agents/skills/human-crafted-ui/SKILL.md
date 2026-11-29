---
name: human-crafted-ui
description: Create distinctive, polished, production-ready web interfaces with deliberate art direction, coherent color systems, strong typography, intentional composition, purposeful interaction, accessibility, and performance. Use when building, redesigning, or significantly styling websites, web apps, dashboards, landing pages, and product interfaces. Avoid generic AI-generated visual patterns.
---

# Human-Crafted UI — Visual Design & Art Direction Skill

## Mission

Design interfaces that feel intentionally art-directed for their product, audience, and brand—not assembled from a generic AI template.

The goal is **not** to make every project luxurious, dark, minimal, animated, or visually unusual. The goal is to make every project feel specific, coherent, usable, credible, and carefully finished.

Treat this skill as a design decision system, not as a fixed theme or component library.

## 1. Mandatory operating principles

1. **Understand before styling.** Inspect the existing repository, framework, routes, components, assets, design tokens, and constraints before changing the UI.
2. **Design for the product.** Identify the product category, audience, primary user task, brand personality, content density, trust requirements, and conversion goal.
3. **Choose one clear art direction.** State a short visual concept before implementation. Every major choice should support it.
4. **Build a system, not isolated screens.** Define semantic color, typography, spacing, radius, elevation, and interaction tokens. Reuse them consistently.
5. **Content drives composition.** Use realistic product copy, data, and imagery. Do not fill layouts with meaningless placeholder text.
6. **Distinctiveness must not damage usability.** Navigation, readability, accessibility, responsive behavior, and performance take priority over decorative effects.
7. **Do not invent brand assets.** Use supplied logos, photographs, product data, and brand guidelines. If absent, choose a restrained, clearly provisional direction.
8. **Preserve working behavior.** Do not replace functional flows, remove features, or introduce fake controls merely to improve appearance.
9. **Verify the result.** Run the project, inspect the actual rendered interface at desktop and mobile sizes, and correct visual and functional defects.
10. **Explain meaningful trade-offs.** Briefly report the chosen direction, important design decisions, verification performed, and any remaining limitations.

## 2. First inspect the project

Before implementation:

- Read the project instructions and relevant package/configuration files.
- Identify the framework, styling approach, component library, routing, and build commands.
- Inspect existing pages and reusable components.
- Review available logos, images, fonts, icons, and brand references.
- Identify existing design tokens and preserve useful conventions.
- Determine whether the task is a new product, a redesign, or an extension of an established interface.
- Avoid adding dependencies when existing project capabilities are sufficient.

Do not rewrite the application architecture for a visual task unless necessary.

## 3. Establish art direction

Write a concise internal design brief with:

- Product and audience
- Primary user action
- Brand attributes (3–5 adjectives)
- Chosen visual concept
- Light, dark, or mixed theme and why
- Palette family and accent strategy
- Typography direction
- Layout/composition strategy
- Image/illustration direction
- Motion level: none, subtle, or expressive
- Accessibility and performance constraints

Examples of valid directions:

- Calm editorial — warm paper neutrals, ink typography, restrained accent, generous whitespace.
- Technical instrument — deep neutral surfaces, precise typography, clear data hierarchy, functional status colors.
- Organic premium — forest/sage tonal palette, warm off-white, tactile imagery, restrained borders.
- Expressive commerce — confident display typography, vivid but controlled accent, strong product photography.
- Contemporary editorial — asymmetric grid, large type, deliberate cropping, subtle transitions.

Do not apply the same direction to every project. A hospital booking system, a finance dashboard, a creative portfolio, and a playful consumer brand need different visual decisions.

## 4. Color system and palette discipline

### 4.1 Use semantic tokens

Never scatter arbitrary HEX values throughout components. Define semantic tokens centrally and map them to actual values.

Minimum semantic roles:

- `background`: page canvas
- `surface`: cards, panels, menus
- `surface-raised`: elevated or floating surfaces
- `surface-muted`: subdued sections
- `text-primary`: main readable text
- `text-secondary`: supporting text
- `text-muted`: low-emphasis metadata
- `border`: standard boundaries
- `border-strong`: emphasized boundaries
- `primary`: main brand/action color
- `on-primary`: readable foreground on primary
- `primary-soft`: subtle primary tint
- `secondary`: secondary action or supporting hue
- `accent`: limited highlight color
- `success`, `warning`, `danger`, `info`: semantic states
- `focus-ring`: visible keyboard focus

Use paired foreground/background roles. Never assume white text works on every accent or dark text works on every pale color.

### 4.2 Palette selection rules

- Start with a small palette: neutral foundation, one dominant hue, one supporting hue, and at most one distinctive accent unless the brand requires more.
- Prefer a coherent tonal scale over unrelated attractive swatches.
- Use saturation intentionally. Large surfaces usually need quieter colors; strong saturation is more effective in small, meaningful areas.
- Avoid using gradients as a substitute for a real palette.
- Avoid pure black and pure white as defaults when a softer neutral improves the chosen direction; use them when the brand or contrast requires them.
- Do not make every card, section, button, and badge a different color.
- Keep status colors semantically consistent.
- Test text and controls against their actual rendered backgrounds.
- Support light and dark themes only when they serve the product; do not add a theme toggle as decoration.

### 4.3 Reference palettes supplied with this skill

These five palettes are visual references, not mandatory defaults. Their shared character is deep chromatic foundations, controlled saturation, gradual tonal progression, and soft pale endpoints.

**Forest / deep sage**
`#101D1B` · `#243B36` · `#3D5C53` · `#729087` · `#ABC1B6` · `#E3ECE4`

**Plum / lavender**
`#19151F` · `#332B40` · `#51445F` · `#796C87` · `#B1A6BA` · `#E7E0E9`

**Midnight / slate blue**
`#101C25` · `#203746` · `#355B6A` · `#63899A` · `#A3BBC4` · `#E1EAEB`

**Olive / muted green**
`#101C18` · `#233B30` · `#3F5D48` · `#71866B` · `#A9B69A` · `#E1E5D5`

**Burgundy / dusty rose**
`#270F18` · `#49202D` · `#713747` · `#A05F70` · `#D0A0AA` · `#F0DDE0`

Do not assign these palettes to semantic roles by index without checking contrast and intended usage. The darkest swatch is not automatically suitable for body text, and the lightest swatch is not automatically suitable for all page backgrounds.

### 4.4 Example token structure

Adapt values to the selected art direction. This is an example only:

```css
:root {
  color-scheme: light;
  --color-background: #f6f5f0;
  --color-surface: #ffffff;
  --color-surface-muted: #eeeee8;
  --color-text-primary: #202522;
  --color-text-secondary: #626b65;
  --color-border: #dfe3dc;
  --color-primary: #315b4c;
  --color-on-primary: #ffffff;
  --color-primary-soft: #e5eee8;
  --color-accent: #b47755;

  --font-display: "Chosen Display Font", Georgia, serif;
  --font-body: "Chosen Text Font", Arial, sans-serif;

  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-6: 1.5rem;
  --space-8: 2rem;
  --space-12: 3rem;
  --space-16: 4rem;

  --radius-sm: 0.375rem;
  --radius-md: 0.75rem;
  --radius-lg: 1rem;
}
```

Do not copy this sample blindly. Replace the palette and typography with decisions appropriate to the actual product.

## 5. Typography is a primary design tool

- Choose typography based on brand personality and reading conditions.
- Use one strong family or a deliberate pairing; avoid collecting fonts without purpose.
- Establish a clear scale for display, heading, body, label, and metadata text.
- Control line length, line height, weight, and letter spacing.
- Use large display type only where it improves hierarchy or brand expression.
- Body text must remain comfortable at real device sizes.
- Avoid making every heading uppercase, every label tracked out, or every paragraph tiny.
- Load only the required font weights and subsets.
- Provide sensible system fallbacks.
- Never use text as an image when real text can be rendered.

## 6. Layout and composition

- Establish a consistent spacing scale and responsive container widths.
- Use grid and alignment intentionally; break symmetry only when it improves hierarchy or storytelling.
- Create visual rhythm through section spacing, content density, image scale, and typography—not random decoration.
- Give the primary task the strongest visual priority.
- Use whitespace to separate meaningful groups, not to hide missing content.
- Avoid identical repeated card grids when a table, list, editorial section, timeline, comparison, or split layout communicates better.
- Do not wrap every piece of content in a rounded rectangle.
- Use borders, shadows, and surface changes sparingly and consistently.
- Avoid arbitrary floating shapes, blobs, circles, and decorative lines without a compositional purpose.
- Keep alignment, column widths, and vertical rhythm consistent across related pages.

## 7. Components and interaction

- Build reusable components around real repeated patterns, not abstractions that make the UI harder to maintain.
- Give buttons clear hierarchy: primary, secondary, tertiary, and destructive where needed.
- Make links visually recognizable as links.
- Provide hover, focus-visible, active, disabled, loading, success, and error states where relevant.
- Use consistent input labels, helper text, validation, and error placement.
- Make empty, loading, and failure states intentional and useful.
- Do not use emoji as a substitute for a coherent icon system.
- Use one consistent icon family and consistent stroke/size conventions.
- Avoid unnecessary tooltips, custom cursors, carousels, and modal dialogs.
- Do not make non-interactive elements look clickable.
- Do not create controls that have no working behavior.

## 8. Imagery, texture, and visual assets

- Prefer authentic product screenshots, real photography, supplied brand assets, or carefully art-directed illustrations.
- Images should support the content and have consistent lighting, color treatment, crop, and aspect ratio.
- Do not use unrelated stock images merely to fill empty space.
- Avoid generic AI-looking hero illustrations, random 3D blobs, fake dashboards, and decorative device mockups unless they genuinely fit the product.
- Use gradients, grain, blur, glass effects, and texture only when they reinforce the art direction.
- Keep text readable over imagery with deliberate overlays and tested contrast.
- Optimize image formats, dimensions, and loading behavior.
- Provide meaningful alternative text for informative images and empty alt text for purely decorative images.

## 9. Motion and effects

Motion must communicate state, hierarchy, continuity, or feedback.

Good uses:
- Short state transitions
- Button and input feedback
- Menu/dialog transitions
- Subtle reveal when it clarifies content order
- Product-specific interaction demonstrations

Avoid:
- Animation on every element
- Long intro sequences that delay access to content
- Scroll-jacking
- Constant floating or pulsing decorations
- Parallax without a clear purpose
- Excessive blur and glassmorphism
- Motion that blocks reading or interaction

Respect `prefers-reduced-motion`. Keep animation performant and avoid animating layout-heavy properties when a transform or opacity transition is sufficient.

## 10. Responsive behavior

Design for small screens as a real layout, not a compressed desktop screenshot.

- Check narrow mobile, typical mobile, tablet, and desktop widths.
- Reflow grids and navigation deliberately.
- Preserve content priority and readable type.
- Prevent horizontal overflow.
- Keep touch targets comfortably usable.
- Ensure dialogs, menus, tables, and forms work on touch devices.
- Do not hide essential content simply to make a mobile layout look cleaner.

## 11. Accessibility and quality requirements

Target WCAG 2.2 AA where applicable.

- Normal text contrast: at least 4.5:1.
- Large text contrast: at least 3:1.
- Essential UI component boundaries and graphical indicators: at least 3:1 against adjacent colors where WCAG requires it.
- Never communicate status using color alone; add text, icons, or another cue.
- All interactive elements must be keyboard accessible.
- Focus indicators must be visible.
- Inputs must have programmatic labels.
- Preserve semantic HTML and heading order.
- Use appropriate accessible names and states.
- Check zoom/reflow and reduced-motion behavior.

If a proposed visual treatment fails contrast, adjust the token pairing rather than shipping unreadable text.

## 12. Anti-patterns: avoid the generic AI-template look

Do not automatically produce:

- A centered hero with a giant gradient headline, two pill buttons, and floating dashboard mockup.
- The same navbar, hero, three feature cards, logo strip, testimonials, pricing, and FAQ sequence for every business.
- Purple/blue neon gradients as a default.
- Glassmorphism on every panel.
- Excessive rounded cards and pill-shaped controls.
- Random abstract blobs, glowing orbs, grid backgrounds, and decorative sparkles.
- Tiny gray text and low-contrast metadata.
- Identical spacing and card composition in every section.
- Fake metrics, fake testimonials, fake client logos, or invented product screenshots.
- Stock photography that does not match the brand or audience.
- Animation added only to make the page appear sophisticated.
- Arbitrary font combinations or too many font weights.
- A dark theme simply because it looks futuristic.
- A light theme simply because it looks clean.

These patterns are not forbidden in every context. Use one only when it is justified by the product, brand, reference, or user request—not because it is the easiest default.

## 13. Required implementation workflow

### Phase A — Discover
Inspect the codebase, assets, existing UI, product requirements, and constraints.

### Phase B — Decide
Write the art direction and define semantic design tokens before styling multiple pages.

### Phase C — Compose
Design the information hierarchy, page structure, typography, layout, and imagery around real content.

### Phase D — Implement
Use the project's existing stack and conventions. Build reusable patterns and preserve functional behavior.

### Phase E — Inspect
Run the application. Inspect actual rendered pages at desktop and mobile sizes. Check console/build errors, overflow, broken images, inconsistent spacing, contrast, and interaction states.

### Phase F — Refine
Fix the largest visual and usability defects first. Do not add decorative effects to compensate for weak hierarchy or poor content.

### Phase G — Report
Summarize:
- Art direction selected and why
- Main visual system decisions
- Pages/components changed
- Commands and checks run
- Responsive/accessibility checks performed
- Known gaps or assumptions

Never claim a check passed unless it was actually run.

## 14. Final acceptance checklist

Before declaring the work complete, verify:

- [ ] The design has a recognizable concept tied to the product.
- [ ] The result does not look like an unmodified starter template.
- [ ] Colors come from semantic tokens and form a coherent palette.
- [ ] Text/background combinations have been contrast-checked.
- [ ] Typography has a deliberate hierarchy and remains readable.
- [ ] Layout has consistent spacing, alignment, and responsive behavior.
- [ ] Components share coherent states, radii, borders, and elevation.
- [ ] Imagery is relevant, consistent, and optimized.
- [ ] Motion is purposeful and reduced-motion is respected.
- [ ] Keyboard focus and essential interaction states work.
- [ ] No fake content, dead controls, broken assets, or obvious placeholders remain.
- [ ] The app builds and the important flows still work.
- [ ] Desktop and mobile rendered output have been inspected.

## 15. How to interpret user instructions

- If the user provides a reference, analyze its composition, typography, palette, density, and interaction—not just its colors.
- If the user supplies brand colors, preserve them and build accessible semantic roles around them.
- If the user requests a specific style, follow it while protecting usability and accessibility.
- If requirements conflict, explain the conflict and choose the option that best preserves the product's core task.
- If information is missing, make conservative, reversible assumptions and state them. Ask only when the missing decision materially changes the result.
- Do not force the five reference palettes into a project whose brand or audience calls for another direction.

## Design standard

A successful result should feel **specific, coherent, credible, usable, and finished**. It should not merely look expensive in a screenshot; it must work as a real product.
