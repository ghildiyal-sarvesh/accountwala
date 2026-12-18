# accountwala.co.in

Status as of 18 Dec 2026

## Summary
Marketing site for **ACME Commerce Education & Job Placements**, Jwalapur, Haridwar, run by **Harkesh Mohan ("The Tax Guru")**. One static page, no build step, no framework, hosted free on Cloudflare Pages. Edit the files in `site/`, push, and GitHub Actions deploys it.

## Where things live

| Path | What it is |
|---|---|
| `site/index.html` | The whole page: copy, styles, structured data (JSON-LD), share tags |
| `site/images/` | Photos. Never upscale; max display ≈ source width ÷ 2 |
| `site/og.jpg` | 1200×630 share image (WhatsApp, LinkedIn, Facebook) |
| `site/sitemap.xml`, `robots.txt`, `llms.txt` | Search and AI-search files. Update `lastmod` when content changes |
| `tools/og/og.html` | Source of the share image (render at 1200×630 in Chrome) |
| `docs/FACTS.md` | Every claim on the site and where it comes from |
| `docs/BRAND.md` | Colours, type, layout and voice rules |
| `.github/workflows/deploy.yml` | Deploys `main` → production, `dev` → dev |

## How to make a change

Sarvesh laid out the base. How you work from here is up to you. The default flow:

| Step | What happens |
|---|---|
| 1. Work on `dev` (or a branch off it) | Preview locally: `python3 -m http.server 8080 -d site` |
| 2. Push to `dev` | Auto-deploys to **https://dev.accountwala.co.in** (hidden from Google) |
| 3. Happy with it? Merge `dev` into `main` | Auto-deploys to **https://accountwala.co.in** |

- No approvals needed. `main` only blocks force-pushes and deletion.
- Every fact added must go in `docs/FACTS.md` with a source. Don't invent numbers, fees or placements.

## Accounts (owner only)
- Hosting: Cloudflare Pages project `accountwala`; DNS on Cloudflare (nameservers set at Spaceship).
- Search: Google Search Console (domain property) and Bing Webmaster Tools; sitemap submitted to both.
- Secrets in GitHub: `CLOUDFLARE_API_TOKEN` (Pages: Edit only), `CLOUDFLARE_ACCOUNT_ID`.

## Still open
- Fees and batch timings: not published yet.
- WhatsApp broadcasting: confirm whether ACME offers it before adding to the site.
