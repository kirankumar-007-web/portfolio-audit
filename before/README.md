Live site: https://<your-username>.github.io/<repo-name>/ (add after publishing)

# Kiran Kumar — Personal Portfolio

A clean, responsive, mobile-first personal portfolio website for **Kiran Kumar**, built with plain HTML5 and CSS3—no frameworks, no build step, and no external dependencies.

## Features

- **Mobile-first responsive layout**: Adapts cleanly from 320px/360px phones up to tablets and wide desktop screens using CSS Grid and Flexbox.
- **Accessible by design**: Semantic landmarks (`nav`, `header`, `main`, `section`, `footer`), a "Skip to content" link, single `h1` heading hierarchy, visible `:focus-visible` outlines, and WCAG AA contrast ratios across all text, links, tags, and badges.
- **Zero JavaScript required**: Compact wrapping navigation on mobile and smooth CSS anchor scrolling (respecting `prefers-reduced-motion`).
- **Sample project placeholders**: Includes three clearly labelled sample project cards (*Personal Blog Layout*, *Landing Page Redesign*, and *To-Do List App*) ready to be replaced with Kiran's real projects before publishing.
- **Easy to customize**: All personal text is documented in a single comment block at the top of `index.html`, and all paths are relative for seamless hosting on GitHub Pages.

## How to Run Locally

1. Download or open the project folder.
2. Double-click `index.html` (or open it in any modern web browser).

No server, package manager, or build step is required.

## Project Structure

```text
.
├── assets/
│   ├── avatar-kk.svg
│   ├── project-availability.svg
│   ├── project-coffee.svg
│   └── project-notes.svg
├── css/
│   └── style.css
├── screenshots/
│   ├── desktop-1280.png
│   └── mobile-360.png
├── index.html
└── README.md
```

## How to Publish with GitHub Pages

1. Push the project files to your GitHub repository.
2. Open your repository on GitHub and go to **Settings > Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Choose the **`main`** branch and **`/ (root)`** folder, then click **Save**.
5. Once published, copy your live URL and update line 1 of this `README.md`.

## Screenshots

### Mobile (360px)

![Mobile portfolio view at 360px width](screenshots/mobile-360.png)

### Desktop (1280px)

![Desktop portfolio view at 1280px width](screenshots/desktop-1280.png)
