# Stratagem AI

Landing page for https://stratagem-ai.app, served by GitHub Pages from `main`. The `CNAME` file sets the domain. Pushing to `main` deploys; the live site updates about a minute later.

Account names, project IDs and other private details are kept in the Notion page "Stratagem AI: setup and running log", not here, because this repo is public.

## What's in the repo

| Path | What it is |
|---|---|
| `index.html` | English page |
| `zh/index.html` | Simplified Chinese page (same layout and logo) |
| `assets/` | Images used by the pages: logo mark, favicon, hero map, seal, share image (`og-image.jpg`, 1200×630) |
| `brand/` | YouTube banner and profile picture, plus `banner-src/` to re-render the banner |
| `robots.txt`, `sitemap.xml`, `llms.txt` | Search and AI-search files. `robots.txt` allows the AI crawlers |

## How the site is wired

| Piece | Setup |
|---|---|
| Domain | `stratagem-ai.app`, DNS on Cloudflare. `.app` requires HTTPS. |
| Hosting | GitHub Pages from `main`, behind the Cloudflare proxy, SSL mode Full |
| `www` | `www.stratagem-ai.app` redirects (301) to the apex at Cloudflare |
| Subdomains | `deep-thinker.stratagem-ai.app` (DeepThinker) and `idea-assay.stratagem-ai.app` (Idea Assay), both on Vercel. They are not linked from the landing page for now. |
| Email | `frank@stratagem-ai.app`, through Cloudflare Email Routing |
| Analytics | Google Analytics 4, measurement ID `G-781VR7GDGM` (tag in the `<head>` of both pages), plus Cloudflare Web Analytics |
| YouTube | [@StratagemAI](https://www.youtube.com/@StratagemAI) |
| Logo | Dragon S (`assets/logo-mark.png`) as the mark; brush S stays as the favicon |

## Editing rules

- Change the English and Chinese pages together, and keep their JSON-LD, `hreflang` links and FAQ in step.
- The visible "S" in the wordmark is the logo image; a visually hidden `S` keeps the text reading "Stratagem AI" for search engines.
- After changing `og-image.jpg`, social sites may show the old preview for a few days.

## Change log

| Date | Change |
|---|---|
| 2026-12-16 | Zoomed share image so the name and headline read at preview size (suggested by Muse) |
| 2026-12-15 | Google Analytics added |
| 2026-12-15 | "Shifting markets" changed to "changing competitive landscapes" |
| 2026-12-15 | DeepThinker and Idea Assay taken off the site for now; YouTube only (to restore, revert `258f859`) |
| 2026-12-15 | Dragon S logo; banner lockup hero; Chinese page; search and AI-search files |
| 2026-12-14 | First landing page |
