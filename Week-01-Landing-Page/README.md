# Forma — Startup Landing Page

A clean, responsive landing page for **Forma**, a fictional project-planning startup. Created for **Week 1 of the Devsphere Front-End Development internship**, covering UI layout using HTML and CSS.

## How to run

Open `index.html` in a modern browser. No installation or build step is needed.

For an optional local server, run this command in the project directory:

```sh
python -m http.server 8000
```

Visit `http://localhost:8000`. Press `Ctrl+C` in the terminal to stop the server. You can also use VS Code Live Server if already installed.

## Files

```text
index.html                         Semantic page content
information.html                   Company, contact, privacy, and terms
styles.css                         Design tokens, Flexbox, and responsive CSS
README.md                          Project documentation
design-system/forma/MASTER.md      Current global design system
design-system/forma/pages/landing.md
                                   Final page-specific design decisions
```

## Page structure

- **Navbar:** original Forma logo, Features, Workspace, and Meet Forma links.
- **Hero:** concise product message, two section links, and a workspace illustration.
- **Features:** three cards covering planning, communication, and progress.
- **Footer:** compact Product, Company, and Legal groups, copyright, and a back-to-top link. Company and legal links open the matching section of `information.html`.

The page uses **Flexbox** for its main layouts. The two-column hero and feature cards stack below 900px. Mobile navigation stays visible without a JavaScript menu. There are no frameworks, scripts, or build dependencies.

## Design system

The **ui-ux-pro-max** skill informed the visual direction:

- `project management SaaS professional --design-system`: SaaS typography and layout patterns. The final emerald palette follows the supplied project colors.
- `minimalism professional SaaS --domain style`: Minimalism & Swiss Style, emphasizing functional layouts, white space, and high contrast.
- `professional neutral sans --domain typography`: Minimal Swiss, using Inter for clean, neutral typography.

The final design uses a restrained palette:

| Element | Choice |
| --- | --- |
| Typeface | Inter, with Segoe UI, Arial, and sans-serif fallbacks |
| Background | `#f7faf8` |
| Main text | `#172c25` |
| Supporting text | `#51675d` |
| Primary accent | `#047857` |
| Primary hover | `#065f46` |
| Animated glow | `#86d7b3` |
| Light accent | `#e7f5ed` |
| Footer | `#142e25` |
| Maximum content width | 1184px |
| Spacing | Multiples of 4px and 8px |

The current palette and typography are documented in `design-system/forma/MASTER.md`; page-specific layout and motion decisions are recorded in `design-system/forma/pages/landing.md`. The final design omits heavy motion, carousels, rotated panels, floating cards, and repetitive sections. CSS is organized by section with one declaration per line.

The compact layout uses a 64px desktop navbar inside an inset frame, a 48px maximum hero heading, 32–44px section spacing, and 18–20px feature-card padding. Body text stays at 16px for readability, and buttons retain a minimum 44px height.

## Watermelon UI design reference

Reviewed the published examples in [Watermelon UI](https://ui.watermelon.sh/) as design references, then implemented original HTML and CSS suited to Forma:

- [Hero 22](https://ui.watermelon.sh/block/hero-22): calm composition, compact navigation, and small calls to action. Forma keeps its emerald palette and Inter typeface.
- [Shimmer Button](https://ui.watermelon.sh/animated-components/shimmer-button): subtle hover feedback, adapted as a gentle hover shine and short color/shadow transitions. The shine is pointer-hover feedback, with no automatic loop.
- [Onboarding Checklist](https://ui.watermelon.sh/animated-components/onboarding-checklist): clear progress and completion feedback, adapted to the existing illustrative task list.
- [Feature 3](https://ui.watermelon.sh/block/feature-3), [Navbar 3](https://ui.watermelon.sh/block/navigation-3), and [Footer 1](https://ui.watermelon.sh/block/footer-1): component grouping and navigation structure.

Visual refinements include a faint technical grid with a finite aurora background, an inset navbar, layered preview borders and shadows, lightly tinted cards, and a restrained footer glow. The centered hero bounds its columns to 480px and 460px with a 40px desktop gap. Card hover lifts by 4px over 200ms only on fine pointers with hover support. Reduced motion removes the lift and all button/card/link transitions. All effects use CSS; no Watermelon components, packages, or framework code were installed. [MotionSites Backgrounds](https://motionsites.ai/backgrounds) also informed the restrained ambient-light treatment.

## Motion design

UI UX Pro Max guides the existing design system and accessibility; Emil Design Engineering informs the stagger, short hover feedback, and custom easing; Apple Design informs restrained depth and immediate interaction feedback.

- The emerald and soft-mint aurora plays once for 4.8 seconds, then stays still.
- The ambient preview glow plays once for 4.2 seconds.
- The hero heading, description, buttons, and preview enter in a short stagger; the last entrance finishes at 940ms.
- The technical grid remains static. Background and entrance keyframes animate only transform and opacity, not layout, filters, or gradient positions.
- Button shine runs only on fine-pointer hover. Cards retain their 4px hover lift and 200ms transition.
- Reduced motion disables automatic motion, card lift, press scaling, and shine. Increased contrast hides decorative backgrounds.
- Keyboard focus finishes the current hero entrance immediately; links never wait for animation.

All automatic decoration stops within five seconds, so no pause control is required. There are no looping animations, runtime scripts, or added dependencies.

## Accessibility and responsive behavior

- Semantic landmarks and a clear heading hierarchy with one primary heading.
- A skip-to-content link and visible keyboard focus outlines.
- Decorative SVGs hidden from assistive technology; meaningful task status icons labeled.
- Text labels supplement status colors.
- Navigation and CTA links have a minimum 44px target height.
- Reduced-motion support and a forced-colors fallback.
- Flexible wrapping, responsive gutters, and no fixed page height.

Google Fonts is the only external resource. The fallback font keeps the page usable offline.

## Validation

Checked the final page in an isolated headless Chrome renderer:

- Layout widths: 320px, 375px, 768px, 812px landscape, 1024px, and 1440px.
- No horizontal overflow at those widths, including 200% text sizing on a 375px viewport.
- Visually reviewed full-page desktop and phone screenshots.
- Reduced-motion preference disables smooth scrolling.
- Main, supporting, button, and footer text colors pass a 4.5:1 contrast check.
- Internal anchor targets exist, IDs are unique, and the page contains one primary heading, three feature cards, and no scripts.

Before submission, also check keyboard navigation in your browser using `Tab`. Navigation, footer, and CTA links point to real page sections, including company, contact, privacy, and terms information.

## Scope

This is a static portfolio concept, not a live service. The workspace is an illustration; sample names and tasks are fictional. The illustrated project contains five tasks in total, with three sample rows shown. There is no login, registration, backend, or form submission.

Company, contact, privacy, and terms information is clearly scoped to the demonstration. There is no invented support inbox or business address, and the legal text is not presented as a production contract. Replace these details with verified business information and appropriate policies before a real product launch.

Customize the copy in `index.html` and the CSS custom properties at the beginning of `styles.css`.
