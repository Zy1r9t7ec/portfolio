# Portfolio

Source for my personal portfolio site, live at https://zy1r9t7ec.github.io/portfolio/. It is a single-page React app with two views: a home page (about, selected work, experience, education, skills) and a projects page that links to each project's repository.

## Stack

- React 19 and TypeScript, built with Vite
- Tailwind CSS 4, with a few shadcn/ui-style components (Radix UI)
- Framer Motion for the scroll and entrance animations
- wouter for routing, using hash-based URLs (`/#/projects`) so routes work on GitHub Pages without a server-side fallback
- gh-pages for deployment

## Running it locally

Requires Node.js. The repo has both `package-lock.json` and `pnpm-lock.yaml`; either npm or pnpm works for development.

```bash
npm install
npm run dev      # dev server on http://localhost:3000/portfolio/
npm run build    # type-check (tsc -b) and build to dist/public
```

## Deploying

```bash
npm run deploy
```

`predeploy` runs the build, then `gh-pages` publishes `dist/public` to the `gh-pages` branch. Vite's `base` is set to `/portfolio/` to match the GitHub Pages path.

## Project structure

```text
client/
  index.html            page shell, fonts, meta tags
  src/
    App.tsx             router (Home, Projects, NotFound)
    pages/Home.tsx      main page content
    pages/Projects.tsx  project list with descriptions and repo links
    components/         Navigation, BackToTop, ErrorBoundary, ui/ (shadcn components)
    index.css           Tailwind setup and theme
server/index.ts         optional Express server for serving the built files
vite.config.ts          build config (root is client/, output is dist/public)
```

Site content (projects, experience, skills) is written directly in `Home.tsx` and `Projects.tsx`; there is no CMS or data file.
