# Devsphere Front-End Development Internship

A collection of front-end development projects completed during my internship at **Devsphere**, focused on modern UI/UX design, responsive layouts, accessibility, and clean implementation.

Each weekly project has its own folder and documentation, making this repository easy to extend as the internship progresses.

## Completed projects

| Week | Topic | Project | Status |
| --- | --- | --- | --- |
| 01 | UI layout using HTML and CSS | [Forma - Startup Landing Page](Week-01-Landing-Page/) | Complete |

### Week 01: Forma

A professional landing page for a fictional team productivity startup, built with **HTML and CSS only**.

- Responsive navigation, a balanced hero with a workspace preview, three feature cards, and a structured footer.
- Flexbox layouts, reusable CSS design tokens, and responsive typography.
- A restrained aurora background, staggered hero entrances, and subtle hover feedback.
- Automatic decorative motion finishes within five seconds; reduced-motion preferences are respected.
- Semantic HTML, keyboard focus styles, readable contrast, and mobile-friendly layouts.
- Company, contact, privacy, and terms information clearly scoped to the portfolio demonstration.
- Project documentation and the design-system decisions used during development.

[Read the Week 01 documentation](Week-01-Landing-Page/README.md)

## Repository structure

```text
devsphere-frontend-internship/
|-- .gitignore
|-- README.md
`-- Week-01-Landing-Page/
    |-- index.html
    |-- information.html
    |-- styles.css
    |-- README.md
    `-- design-system/
        `-- forma/
            |-- MASTER.md
            `-- pages/
                `-- landing.md
```

Future weekly projects will use separate folders such as `Week-02-Project-Name/`, with their own README files and setup instructions.

## Run Week 01 locally

Clone the repository:

```sh
git clone https://github.com/AwaisAli-dotcom/devsphere-frontend-internship.git
cd devsphere-frontend-internship
```

Open `Week-01-Landing-Page/index.html` in a modern browser. No dependency installation or build step is required.

Alternatively, serve the repository using Python:

```sh
python -m http.server 8000
```

Visit [localhost:8000/Week-01-Landing-Page/](http://localhost:8000/Week-01-Landing-Page/). Stop the server with `Ctrl+C`.

The Inter font loads from Google Fonts; the page uses a local fallback font when offline.

## Skills and development focus

- Semantic HTML and maintainable CSS
- Flexbox, alignment, spacing, and responsive design
- UI/UX design systems, typography, and color
- Accessible interactions and reduced-motion support
- Lightweight CSS animation and visual polish
- Git, GitHub, and clear project documentation

Design research for Forma used UI UX Pro Max, Emil Design Engineering, and Apple Design, with inspiration from Watermelon UI and MotionSites. The implementation uses native HTML and CSS without JavaScript or UI framework dependencies.

## Repository scope

This repository contains project source and development documentation. Personal documents, internship offer letters, credentials, local editor settings, and confidential material are excluded.

Forma is a fictional portfolio concept. Its workspace preview and legal information do not represent an operating business or a production service.
