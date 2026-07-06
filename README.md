# Sumit Bera — Portfolio

A premium, single-page developer/data-analyst portfolio built with React + Vite. Dark plum background with a neon lime + warm peach accent palette, glowing HUD-style corner brackets on every card, scroll-spy navigation, and click-to-view credential modals for real achievements and certificates.

## Features

- **Sticky nav** with a sliding active-tab indicator and mobile hamburger menu
- **Skills** section with category tabs, animated proficiency bars, and a stable, flicker-free hover/tap interaction
- **Projects** with premium cards and a detail modal (features, role, stack, links)
- **Education** timeline, **Achievements**, and an **Experience** (internship) section — both with real certificate images that open full-size in a modal on click
- **Contact** section with a copy-to-clipboard email button and a pre-filled mailto form
- Scroll-reveal animations, a reading-progress bar, and a "back to top" button
- No external CSS framework — all styling is plain CSS-in-JS (a single template string), so there's nothing extra to configure

## Tech Stack

- [React 18](https://react.dev/)
- [Vite](https://vitejs.dev/) — build tool & dev server
- [lucide-react](https://lucide.dev/) — icon set

## Getting Started

```bash
# 1. Install dependencies
npm install

# 2. Run the dev server
npm run dev

# 3. Build for production
npm run build

# 4. Preview the production build locally
npm run preview
```

The dev server runs at `http://localhost:5173` by default.

## Project Structure

```
sumit-portfolio/
├── index.html          # HTML entry point
├── package.json
├── vite.config.js
├── src/
│   ├── main.jsx         # React root
│   └── App.jsx          # Entire portfolio (data + components + styles)
└── README.md
```

All content — name, bio, skills, projects, education, achievements, and the internship certificate — lives in constants near the top of `src/App.jsx`. Update those to change the site's content; no other files need to change for content edits.

> Note: the achievement and certificate photos are embedded directly in `App.jsx` as base64 data URIs for portability. For a larger portfolio with many images, moving them into `src/assets/` and importing them normally would keep the component file smaller.

## Deployment

This is a static Vite app, so it deploys anywhere that serves static files:

- **Vercel** — import the repo, framework preset "Vite", no config needed
- **Netlify** — build command `npm run build`, publish directory `dist`
- **GitHub Pages** — run `npm run build`, then deploy the `dist/` folder (e.g. with the `gh-pages` package or GitHub Actions)

## License

Personal portfolio — feel free to fork the structure for your own site, but please swap out the content and images for your own.
