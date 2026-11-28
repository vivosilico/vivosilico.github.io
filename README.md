# VIVOSILICO

Computational Biology & Bioinformatics Research Group — static Astro website.

## Run locally
```bash
npm install
npm run dev
```

## Deploy
Push to GitHub repository named `Vivosilico`. Enable GitHub Pages using **GitHub Actions**.
The workflow in `.github/workflows/deploy.yml` builds and deploys the site.

For a project site, the configured base path is `/Vivosilico`. If you use a repository named
`USERNAME.github.io` instead, change `base` in `astro.config.mjs` to `/`.

## Personalize
Edit `src/pages/index.astro`, `src/pages/people.astro`, and the content pages. Replace
placeholder profile/publication/project entries with verified information before publication.
