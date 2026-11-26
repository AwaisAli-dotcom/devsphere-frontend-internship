# Forma global design system

This master records the current emerald theme. For page-specific layout and motion rules, also read `pages/landing.md` in this directory.

## Product and visual direction

Forma is a fictional workspace for small teams. Use a premium, restrained SaaS presentation with clear hierarchy, compact spacing, readable type, and subtle depth. Preserve the existing logo geometry, content, Flexbox composition, and CSS-only interactions.

## Color tokens

| Role | Value |
| --- | --- |
| Primary accent | #047857 |
| Primary hover | #065f46 |
| Soft accent | #e7f5ed |
| Animated background glow | #86d7b3 |
| Main background | #f7faf8 |
| Main text | #172c25 |
| Supporting text | #51675d |
| Hero supporting text | #344f42 |
| White surface | #ffffff |
| Border | #dce8e1 |
| Accent border | #b3d8c4 |
| Footer | #142e25 |
| Footer supporting text | #bad0c4 |

Apply emerald-derived tones to every accent, gradient, shadow, focus state, icon, and preview detail. Do not reintroduce colors from earlier themes. The supplied project palette is authoritative; skill search recommendations are adapted to it.

## Typography and spacing

- Typeface: Inter, followed by Segoe UI, Arial, and sans-serif fallbacks.
- Body text: 16px, with comfortable leading.
- Display heading: fluid sizing, maximum 48px; tighter tracking at larger sizes.
- Maximum content width: 1184px.
- Hero columns: maximum 480px and 460px with a 40px desktop gap.
- Section spacing: compact 32px to 44px tiers.
- Feature cards: 18px to 20px padding, 12px corners.
- Buttons: 8px corners and at least 44px target height.

## Layout and interaction

Use native HTML and CSS with Flexbox. Keep the navbar, hero, three feature cards, and footer. Use media queries at 1100px, 900px, and 600px. The hero and cards stack below 900px; navigation remains visible on phones. The information page shares this palette and typography.

Automatic aurora motion runs once for 4800ms. The preview glow runs once for 4200ms. Hero entrances finish within 940ms. Feature-card hover lifts by 4px over 200ms without shifting adjacent layout. Button shine is pointer-hover feedback, with no automatic loop. Animate only transform and opacity in keyframes.

## Accessibility and performance

Maintain semantic landmarks, one primary heading per page, descriptive links, visible keyboard focus, and sufficient text and control contrast. Respect reduced motion, increased contrast, and forced colors. Keep focus and content outside clipped decorative layers. Avoid continuous animation, large animated filters, JavaScript, and extra dependencies.

## Design references

UI UX Pro Max informs structure, typography, and accessibility. Emil Design Engineering informs deliberate timing and micro-interactions. Apple Design informs restraint, depth, and immediate feedback. Consult [Watermelon UI](https://ui.watermelon.sh/) and [MotionSites Backgrounds](https://motionsites.ai/backgrounds) for inspiration, adapting them to the existing stack and supplied emerald palette.
