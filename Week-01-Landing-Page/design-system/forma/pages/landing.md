# Forma landing page — final design direction

This page-specific reference refines the current emerald design system in MASTER.md.

## Verified UI UX Pro Max matches

- Style query: `minimalism professional SaaS` → **Minimalism & Swiss Style**. Suitable for professional SaaS tools: functional layout, white space, high contrast, and minimal effects.
- Typography query: `professional neutral sans` → **Minimal Swiss**, using **Inter** for both headings and body copy. This replaces Plus Jakarta Sans to meet the preference for a simpler font.

## Composition

Four clear areas: navbar, split hero, three feature cards, footer. One readable task-list illustration is the visual focus. No rotated panels, floating notifications, overlapping circles, decorative Unicode symbols, or redundant workflow and CTA sections.

Keep the page compact: a 64px desktop navbar inside an inset frame, a 48px maximum hero heading, 32–44px section padding, and 18–20px feature-card padding. Use short feature titles and one-sentence descriptions. Remove supporting captions that repeat the main message. Preserve 16px body text and 44px button targets.

## Tokens

| Token | Value |
| --- | --- |
| Background | #f7faf8 |
| Surface | #ffffff |
| Text | #172c25 |
| Muted text | #51675d |
| Accent | #047857 |
| Accent hover | #065f46 |
| Accent surface | #e7f5ed |
| Animated glow | #86d7b3 |
| Border | #dce8e1 |
| Footer | #142e25 |
| Footer secondary text | #bad0c4 |
| Typeface | Inter; Segoe UI, Arial, and sans-serif fallbacks |
| Content width | Maximum 1184px, adaptive side gutters |
| Card radius | 12px |
| Button radius | 8px |

## Implementation

Use semantic HTML and plain CSS with Flexbox. Declare one CSS property per line and group styles by section. Stack the hero and feature cards below 900px; use smaller gutters below 600px. Keep navigation visible and all section links functional. Provide visible focus states, reduced-motion support, and forced-color fallbacks. No JavaScript or frameworks.

## Footer links

The footer has a short brand introduction and three compact link groups: Product, Company, and Legal. Company, Contact, Privacy Policy, and Terms of Use link to real sections in information.html. The information page shares the same typography and colors and clearly identifies the product and policy text as a portfolio demo. Keep the three link groups alongside each other on phones, with wrapping text and a full-width brand introduction.

## Watermelon reference refinement

Reviewed the official Watermelon descriptions for [Hero 22](https://ui.watermelon.sh/block/hero-22), [Feature 3](https://ui.watermelon.sh/block/feature-3), [Navbar 3](https://ui.watermelon.sh/block/navigation-3), [Footer 1](https://ui.watermelon.sh/block/footer-1), [Shimmer Button](https://ui.watermelon.sh/animated-components/shimmer-button), and [Onboarding Checklist](https://ui.watermelon.sh/animated-components/onboarding-checklist). These are inspiration sources; their React/Tailwind implementations are not project dependencies.

- Preserve Forma branding, Inter, emerald accents, concise copy, and four primary page areas.
- Use an inset navbar with light border/shadow and soft hover surfaces.
- Keep the hero columns bounded to 480px and 460px, with a 40px desktop gap.
- Use a static masked technical grid and emerald and soft-mint aurora behind the hero. The aurora plays once and settles within 4.8 seconds.
- Use layered preview surfaces, a compact project icon, and clear static task rows.
- Use subtle inset button highlights, a pointer-hover shine, and short color, border, and shadow feedback.
- Retain the 4px feature-card lift and 200ms transition on fine hover pointers only.
- Remove transforms and transitions under reduced motion; hide decorative backgrounds under forced colors.
- Keep Product, Company, Contact, Privacy, and Terms navigation, with a restrained footer tint and no new forms or services.

All main layouts remain Flexbox. Do not add libraries, runtime JavaScript, continuous animation, authentication, or extra marketing sections.

## Finite premium motion

Use UI UX Pro Max for structure and accessibility, Emil Design Engineering for deliberate stagger/hover timing, and Apple Design for restrained depth, immediate feedback, and motion preferences. Consult [MotionSites Backgrounds](https://motionsites.ai/backgrounds) and the [Watermelon hero catalog](https://ui.watermelon.sh/blocks/hero) and [Shimmer Button](https://ui.watermelon.sh/animated-components/shimmer-button) for inspiration.

- Aurora: 4800ms, one iteration, no delay; animate transform and opacity only.
- Preview ambient light: 4200ms, one iteration, no delay.
- Entrances: heading 600ms + 80ms delay; description 520ms + 160ms; actions 480ms + 240ms; preview 640ms + 300ms.
- Use the shared cubic-bezier ease-out for entrances and card movement; use smooth symmetric easing for ambient glows.
- Keep content visible by default and enable entrances only under prefers-reduced-motion: no-preference. Finish entrances immediately on keyboard focus without changing the animation name.
- Clip only the background decoration; preserve content and focus-outline bounds.
- Button shine is a hover transition, not an infinite animation, and is disabled for touch/reduced motion/keyboard focus.
- Use stronger hero body text (#344f42) against the colored mesh; keep original typography, layout, content, and all footer links.

No automatic decorative motion may exceed five seconds. No new marketing sections, libraries, or runtime JavaScript.
