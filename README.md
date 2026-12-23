# nandan-thakur.github.io

Nandan Thakur's personal site, served at **https://nandan-thakur.github.io/**.

The site reads as a GitHub profile: an overview page with contribution graph and activity radar, a set of "repositories" for each company (code, issues, pull requests, actions, releases), and a résumé page laid out like a markdown file in a repo.

## Stack

- **Astro 7** with static output, one page per route
- **React 18** islands for the interactive parts (`src/islands/GooglePlayground.tsx`, `client:only`)
- **Tailwind CSS 4** through the Vite plugin
- **TypeScript**
- **@astrojs/sitemap** for `sitemap-index.xml` (the review page is excluded)

## Routes

| Route | What it shows |
| --- | --- |
| `/` | Profile overview: bio, stats, pinned work, contributions, activity |
| `/resume/` | Résumé as a rendered markdown file |
| `/r/<company>/` | Company "repository": readme, stack, highlights |
| `/r/<company>/issues/` | Problems solved, as issues with labels and outcomes |
| `/r/<company>/pulls/` | Shipped changes as merged pull requests |
| `/r/<company>/actions/` | Pipelines and delivery work |
| `/r/<company>/releases/` | Release history |
| `/review/` | Index of every page, used for design review |

`<company>` is one of `american-express`, `thomson-reuters`, `mphasis`.

## Local development

Requires Node 22.

```bash
npm install
npm run dev      # http://localhost:4321
npm run build    # static output in dist/
npm run preview  # serve the built output
```

## Content

All copy and data live in `src/data/`:

- `gh.ts` — profile, companies, commits, issues, pull requests, jobs, releases
- `contributions.ts` — contribution totals and the calendar grid
- `profile.ts` — résumé content and structured data

Images and other static files are in `public/`.

## Base path and links

Internal links and asset references go through `withBase()` in `src/lib/base.ts`, which prefixes the configured `base` from `astro.config.mjs`. The site is a user site, so `base` is `/`. If it is ever served from a sub-path, change `base` there and the links follow.

## Deployment

Pushing to `main` runs `.github/workflows/deploy.yml`, which builds with Node 22 and publishes `dist/` to GitHub Pages. The workflow can also be started by hand from the Actions tab.

---

© 2026 Nandan Thakur
