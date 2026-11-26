# Foxyz site

Personal site built with Astro, published by GitHub Actions to
https://foxyz1302.github.io/.

## Commands

- `npm install` — install dependencies (once)
- `npm run dev` — local dev at http://localhost:4321
- `npm run build` — production build in `dist/`
- `npm run preview` — serve the built site

## Publishing

Push to `main`; `.github/workflows/deploy.yml` builds and deploys to GitHub
Pages (source: GitHub Actions). The public address is `site.url` in
`public/data.json`.

## Gotchas

- Do not add `public/CNAME` while the site uses the default `github.io`
  address. A CNAME file in the deployed artifact re-binds Pages to that
  domain even when Settings → Pages shows no custom domain, and the
  `github.io` address then returns 404.
