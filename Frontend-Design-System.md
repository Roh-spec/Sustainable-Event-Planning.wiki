# Frontend Design System

## Concept
A **glass-over-landscape** interface with a **ledger-style core**. A calm backdrop of organic shapes and fine contour lines sits behind everything. Data lives on solid, ruled surfaces for readability; glass is used only for floating layers (header, live receipts, selected-plan summary, modals).

## Palettes
Defined in one file (`frontend/src/styles/palettes.css`):
- **Sage Dawn** (default, light)
- **Tidepool Night** (dark glass)
- **Kiln & Lagoon** (light, teal and terracotta)

Components use semantic tokens only, never hard-coded colours. In development, add `?palette=a`, `b` or `c` to the URL to compare them.

## Rules that keep it clean
- Glass never goes inside lists or table rows, and never inside other glass.
- Only two corner radii (plus pills for tags); one shadow style.
- Meaning is never conveyed by colour alone.
- No decorative gradients, sparkle icons or emoji.
- Show real units; never display an invented number.

## Accessibility
- WCAG AA contrast, enforced by `npm run check:contrast` for all palettes.
- Reduced motion freezes the backdrop and scroll reveals.
- Reduced transparency turns glass into solid surfaces.
- The complete plan prints cleanly (no backdrop, glass or grain).

## Motion
Only `transform` and `opacity` are animated. Scroll reveals run once. Smooth scrolling uses Lenis and is excluded from form fields.

## Shared components
Ledger table, margin note, stamp, receipt, glass panel, range slider, segmented toggle, empty / error / skeleton states, reveal, waypoint stepper, backdrop and the comparison chart. See `docs/frontend.md` for usage.

## Adding a palette
1. Add a `[data-palette="x"]` block in `palettes.css` with every semantic token.
2. Add the palette to the contrast check and make sure all text pairs pass.
3. Open every page in the new palette, including print preview.