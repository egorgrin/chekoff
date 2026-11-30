# chekoff — web

[Русская версия](README.ru.md)

Back-office UI for ChekOff, built with Angular 22 (standalone components, zoneless change detection), Angular Material and Tailwind CSS v4.

## Commands

| Command | What it does |
| --- | --- |
| `npm ci` | Install dependencies from `package-lock.json` |
| `npm start` | Dev server at http://localhost:4200 with live reload |
| `npm run build` | Production build into `dist/` |
| `npm run watch` | Development build in watch mode |
| `npm test` | Unit tests (Vitest) |

## Styling rules

- **Tailwind** — layout, spacing, grid, typography, simple custom blocks.
- **Angular Material components** are customized only through the theme (`mat.theme`) and `mat.<component>-overrides` mixins in `src/material-theme.scss`. Their internal DOM and CSS classes are not touched.
- **Complex custom components** — plain CSS in the component stylesheet.
- **Colors** — Material tokens are exposed to Tailwind via `@theme inline` in `src/styles.css`, so custom and Material UI share one palette.
