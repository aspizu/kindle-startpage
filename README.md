# Kindle Startpage

[Kindle Startpage](https://aspizu.github.io/kindle-startpage/) is a static Astro site.

## Local development

With Node.js 26 and pnpm 12 installed, run `pnpm install` and `pnpm dev`.
Open [the local site](http://localhost:4321/kindle-startpage/) and edit
[`src/pages/index.astro`](src/pages/index.astro).

## Deployment

GitHub Actions checks each pull request. Pushes to `main` deploy the contents of
`dist/` to GitHub Pages after the checks pass.
