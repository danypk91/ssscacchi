# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Website for **Circolo Scacchi Santa Sabina**, a chess club in Genova (Italy). Built with **Astro 6** (static site, SSG), deployed on Vercel at `santasabina.vercel.app`. All content is in Italian.

## Deployment

Hosted on **Vercel**, connected to the GitHub repo `danypk91/ssscacchi`. Pushes to `main` trigger automatic deploys. Remote uses SSH alias `github-danypk91` (see `~/.ssh/config`).

## Commands

```bash
npm run dev       # Dev server at localhost:4321
npm run build     # Production build to ./dist/
npm run preview   # Preview production build locally
```

Requires Node >= 22.12.0.

## Architecture

- **Astro 6 static site** — no UI framework, pure `.astro` components with scoped `<style>` blocks.
- **Layout**: `src/layouts/BaseLayout.astro` wraps all pages (Header + Footer + `<slot />`).
- **Components**: `src/components/Header.astro` (sticky nav with mobile hamburger), `src/components/Footer.astro`, `src/components/Gallery.astro` (photo gallery with lightbox).
- **Pages**: `src/pages/` — file-based routing. Dynamic routes use `[slug].astro` with `getStaticPaths()`.
- **Content Collections** (`src/content.config.ts`): collections `notizie`, `tornei`, `partite` and `album` — loaded via `glob()` from Markdown files in `src/content/{collection}/`. Schemas validated with Zod.
- **Styling**: Global CSS in `src/styles/global.css` defines CSS custom properties (dark wood-themed palette, typography). Pages add scoped styles. Fonts: Inter (body) + Playfair Display (headings) via Google Fonts.
- **R2 Integration**: `src/lib/r2.ts` scans Cloudflare R2 bucket `santasabina` at build time via S3 API to list photos and generate gallery pages dynamically.
- No build-time tests or linting configured.

## Assets (Cloudflare R2)

Photos and tournament PDFs are stored in the **R2 bucket `santasabina`**, publicly accessible at `https://assets.santasabinascacchi.it`. Structure:

- `foto/{year}/{album}/{file}.jpg` — photo galleries (910+ photos, 2010–2023)
- `tornei/{year}/{slug}_bando.pdf` — tournament regulation PDFs

R2 credentials are in `.env` (local) and Vercel environment variables (production). The `PUBLIC_CDN_URL` env var sets the base URL for all R2 assets.

## Content

To add a news item or tournament, create a `.md` file in the appropriate `src/content/` subdirectory with the required frontmatter fields (see `src/content.config.ts` for schemas). Upcoming events on the homepage are hardcoded in `src/pages/index.astro`.

To add photos, upload them to R2 under `foto/{year}/{album_name}/` and redeploy — the gallery pages are generated automatically at build time.

Albums hosted elsewhere (Mega, Google Drive...) go in `src/content/album/*.md` with frontmatter `title`, `year`, `link`: they appear in `/fotografie/{year}` next to the R2 albums and open the external link (the year appears even without R2 photos).
