# sebthecanadian.ca

Personal site for Seb Lathangue — civic technology, knowledge architecture, data sovereignty, self-hosting, and the digital garden at [cognitivearchitecture.ca](https://cognitivearchitecture.ca/).

## Live URLs

- **Personal site:** https://sebthecanadian.ca/
- **Digital garden:** https://cognitivearchitecture.ca/
- **Contact:** hello@cognitivearchitecture.ca

## Stack

| Layer | Choice |
|-------|--------|
| SSG | Eleventy 3.x (11ty) |
| Templating | Nunjucks |
| Styling | Vanilla CSS with custom properties (no Tailwind, no preprocessor) |
| Content | Markdown + YAML front matter |
| Fonts | Atkinson Hyperlegible (body & UI text), Fraunces (variable serif, display titles), IBM Plex Mono (code + data/terminal devices) — all self-hosted WOFF2 |
| JS | Progressive enhancement only — zero JS in critical path |
| Deployment | GitHub Actions → Cloudflare Workers static assets (`wrangler.jsonc`), serving the domain since 2026-12-11; GitHub Pages still builds as the fallback |
| DNS | Cloudflare (Workers Custom Domains, proxied) |

## Case studies

Case studies are practice pieces: a method told through an invented example,
with nothing specific to any employer. The build won't publish one without a
current clearance record. See `docs/portfolio-clearance.md`.

## Design Direction: Data Druid

Warm parchment and forest accents, hand-built and slowly tended: one voice, many rooms. Parchment light mode and neutral charcoal dark mode, a duotone moss accent (violet in light, fern in dark) with amber, Fraunces / Atkinson Hyperlegible / IBM Plex Mono, and pixel marks at system scale. The current rules are in `docs/brand.md`; `DESIGN_BRIEF.md` is the original 2026-03 contract, kept as history.

## Project Structure

```
sebthecanadian.ca/
├── src/
│   ├── index.njk              # Homepage (h-card, hero, Projects, Now, Writing, profiles)
│   ├── projects.njk           # Projects page (cards from data)
│   ├── writing.njk            # Writing index (h-feed): index rows by type and stage, plus the stage key
│   ├── resume.njk             # Printable résumé (h-resume) — linked from About, not in primary nav
│   ├── now.njk                # /now/ → /#now redirect (Now block lives on home)
│   ├── about.md               # About page (bio, approach, résumé hand-off, contact)
│   ├── colophon.md            # The colophon: how the site is built (old redirect stub retired)
│   ├── uses.md                # /uses page
│   ├── links.md               # Blogroll
│   ├── 404.md                 # Custom 404
│   ├── writing/               # Notes and posts (markdown); notes arrive from Drafts
│   │   ├── hello-indieweb.md  # First native post
│   │   └── tags.njk           # Tag archive pages (/writing/tags/<tag>/)
│   ├── _includes/
│   │   ├── base.njk           # Base HTML layout
│   │   ├── nav.njk            # Primary navigation
│   │   ├── footer.njk         # Footer with colophon row + wordmark
│   │   ├── masthead.njk       # Page title block (S·L stamp + eyebrow + h1 + lede)
│   │   ├── project-card.njk   # Reusable project card
│   │   ├── resume-body.njk    # Shared résumé sections (used by /about/ + /resume/)
│   │   └── post.njk           # h-entry layout for native posts
│   └── assets/
│       ├── css/               # tokens, base, components, utilities, print
│       ├── fonts/             # IBM Plex Mono WOFF2 (self-hosted)
│       ├── img/
│       │   ├── seb-stamp.jpeg # Woodcut portrait (resume, u-photo)
│       │   ├── favicon.svg    # Pixel-conifer favicon (SVG, theme-aware)
│       │   ├── favicon.png    # Pixel-conifer favicon (32x32 PNG fallback)
│       │   └── pixel/         # Pixel art: 404 illustration, dividers, textures
│       └── js/
│           └── theme-toggle.js # Dark/light/system toggle
├── _data/
│   ├── site.json              # Site metadata
│   ├── navigation.json        # Nav links (primary + secondary)
│   ├── projects.json          # Project data
│   ├── profiles.json          # Profile links
│   ├── resume.yml             # Resume data (experience, education, skills)
│   └── gardenPosts.json       # Garden posts snapshot — regenerated at build, kept-last-good on fetch failure
├── scripts/
│   ├── garden-rss.js          # Obsidian Publish → garden posts JSON
│   ├── webmentions.js         # webmention.io → webmentions JSON, unsafe addresses dropped
│   ├── portfolio-check.js     # Case-study clearance gate (runs in every build)
│   └── csp-check.js           # Checks the policy's script hashes against the built pages
├── tools/drafts/              # Drafts action scripts (canonical copies; paste into Drafts)
├── eleventy.config.js         # Eleventy config (ESM)
├── wrangler.jsonc             # What Cloudflare serves (_site/) and how; headers in src/_headers
├── package.json
├── .github/
│   ├── dependabot.yml         # Monthly update PRs for npm packages and Actions
│   └── workflows/
│       ├── build-deploy.yml   # Eleventy build → Cloudflare (live) and GitHub Pages (fallback)
│       ├── pr-check.yml       # Tests + build on every PR, plus a Cloudflare preview link
│       └── webmention.yml     # Telegraph webmention sender, after each push or manual deploy
├── DESIGN_BRIEF.md            # Approved design spec
├── BACKLOG.md                 # Feature roadmap
├── CHANGELOG.md               # Version history
├── CLAUDE.md                  # Orientation for Claude Code sessions
└── docs/
    ├── brand.md               # The current brand rules
    ├── updating-copy.md       # How to change the words on the site, step by step
    ├── writing-pipeline.md    # How writing moves from Drafts to the site (and what's next)
    ├── ux-audit-2026-10-27.md # UI/UX audit: findings, decisions, what was done
    └── archive/               # Archived pre-Eleventy planning docs (provenance only)
```

## Development

```bash
npm install
npm run dev                   # Dev server with hot reload
npm run build                 # Garden sync + Eleventy build → _site/
npm run garden-sync           # Fetch garden posts only (no build)
```

## Writing

Writing starts here (since 2026-10-28), at `/writing/`, linked from the nav and from a Writing block on the home page.

- **Notes** — published from Drafts by the "Publish Note → sebthecanadian.ca" action, which commits `src/writing/<slug>.md` to `main` with `type: note` and `stage: seedling`. `docs/updating-copy.md` → "Publishing a note". How the pipeline fits together, and what comes next: [`docs/writing-pipeline.md`](docs/writing-pipeline.md). The action's script: [`tools/drafts/`](tools/drafts/).
- **Other posts** — markdown files in `src/writing/` (native posts use `syndicated: false`).
- **Garden posts** — still pulled from cognitivearchitecture.ca at build time via `scripts/garden-rss.js` for the Atom feed only, linking out, until they move here.

See `POSSE_POST_TEMPLATE.md` for the manual post front matter structure.

## Maintenance (runbook)

The site is designed to run itself. What that means in practice:

- **Updating the words.** [`docs/updating-copy.md`](docs/updating-copy.md)
  walks through where every piece of copy lives, how to preview, publish
  and confirm a change went live. Written for a non-sysadmin.
- **Daily rebuild.** `build-deploy.yml` has a `schedule:` cron (09:17 UTC daily)
  in addition to push + manual dispatch. Garden posts and webmentions refresh
  on the live site within a day of changing upstream — no commit needed.
- **Keep-last-good data.** `scripts/garden-rss.js` and `scripts/webmentions.js`
  never overwrite `_data/*.json` on a failed fetch. A transient outage keeps
  the last good snapshot and emits a `::warning::` annotation in the Actions
  run — check the workflow summary if the garden looks stale for several days.
  An empty file is only written if no snapshot exists at all (fresh fork).
- **Refreshing snapshots in git.** The committed `_data/gardenPosts.json` is a
  baseline for forks, PR checks, and offline builds. Any successful build
  regenerates it; commit the regenerated file occasionally
  (`npm run garden-sync && git add _data/gardenPosts.json`) to keep the
  baseline current.
- **PR quality gate.** `pr-check.yml` runs on every pull request: full build,
  gardenPosts must parse as a non-empty array, and `_site/{index.html,
  feed.xml,sitemap.xml,404.html}` must exist.
- **Updating Now.** Edit `_data/now.json` (`currently` prose + `updated`
  date). The home page renders the freshness state ("tended today" …
  "resting" … "fallow") from the date automatically.
- **Posting.** Native posts: markdown in `src/writing/` per
  `POSSE_POST_TEMPLATE.md`. Garden posts flow in automatically. Both appear
  in `/feed.xml` (hand-rolled Atom template at `src/feed.njk`, capped at 20).
- **Renewals.** `src/.well-known/security.txt` `Expires:` is set to
  **2027-07-01** — bump it annually.
- **Domain canary.** `domain-check.yml` curls the apex, www, and the feed
  daily (10:43 UTC) and fails the run — which emails the repo owner — if
  any stop answering. It also fails if `http://` stops redirecting to
  `https://` (check Cloudflare's **Always Use HTTPS**, below) or if
  `security.txt` stops serving (check that `src/.well-known` is still
  copied into the build; the GitHub Pages copy also needs
  `include-hidden-files` in `build-deploy.yml`). A red run here almost
  always means DNS or a Cloudflare setting, not the repo (deploys that
  fail keep the last good site up). Cloudflare's **Bot Fight Mode** must stay off for this zone:
  it challenges anything that isn't a browser, which fails this check and
  blocks feed readers and webmention tools (turned off 2026-12-11).
- **DNS (Cloudflare) — how the domain is wired.** Since 2026-12-11 the
  domain is served by the Cloudflare Worker `sebthecanadian-ca`:
  - `sebthecanadian.ca` and `www.sebthecanadian.ca` are Workers **Custom
    Domains**, listed under `routes` in `wrangler.jsonc`. Cloudflare keeps
    their DNS records (proxied) and certificates itself; don't edit those
    records by hand.
  - A **redirect rule** (Rules → Redirect Rules) sends `www` to
    `https://sebthecanadian.ca` with the same path and query, status 301.
  - Zone settings the site relies on: **Always Use HTTPS** on, **Email
    Address Obfuscation** off (it rewrites `mailto:` links), **Bot Fight
    Mode** off (see the domain canary above).

  The July 2026 outage was DNS records vanishing while everything
  repo-side stayed green, so if the canary goes red, check the zone first.

- **Moving back to GitHub Pages (rollback).** GitHub Pages still builds
  from `main` until it is retired, so the move back is DNS only:
  1. Workers → `sebthecanadian-ca` → Settings → Domains & Routes: remove
     both custom domains. Also remove `routes` from `wrangler.jsonc`, or
     the next deploy attaches them again.
  2. Rules → Redirect Rules: delete the `www` redirect.
  3. DNS: add these records back, all **DNS-only (grey cloud)**:

     | Type | Name | Value |
     |------|------|-------|
     | A | `sebthecanadian.ca` | `185.199.108.153` |
     | A | `sebthecanadian.ca` | `185.199.109.153` |
     | A | `sebthecanadian.ca` | `185.199.110.153` |
     | A | `sebthecanadian.ca` | `185.199.111.153` |
     | AAAA | `sebthecanadian.ca` | `2606:50c0:8000::153` |
     | AAAA | `sebthecanadian.ca` | `2606:50c0:8001::153` |
     | AAAA | `sebthecanadian.ca` | `2606:50c0:8002::153` |
     | AAAA | `sebthecanadian.ca` | `2606:50c0:8003::153` |
     | CNAME | `www` | `seb-the-canadian.github.io` |

  4. GitHub repo **Settings → Pages**: confirm the custom domain still
     reads `sebthecanadian.ca` (re-save it if it shows an error) and
     re-enable **Enforce HTTPS** once the certificate re-provisions (can
     take up to an hour after DNS returns).

## Build Status

Redesign sprint (2026-03, COG-250–271), stewardship pass (2026-05-01),
pitch-v1 design sprint (2026-05-02), and the finishing pass (2026-07) are
all complete. See `BACKLOG.md` for open ideas and `CHANGELOG.md` for
version history.

## Fork this site

This repo is readable enough to fork as a starting point for your own personal site. The fastest path to a rebrand without touching layout:

1. **`_data/site.json`** — title, URL, description, author, email.
2. **`_data/profiles.json`** — your rel=me profile links (GitHub, Mastodon, LinkedIn, etc.).
3. **`_data/navigation.json`** — primary + secondary nav items.
4. **`_data/projects.json`** — your project cards.
5. **`_data/resume.yml`** — experience, skills, education.
6. **`src/index.njk`** — hero copy and the h-card block.
7. **`src/assets/img/seb-stamp.jpeg`** — replace with your own portrait (same filename or update references).
8. **`src/assets/img/favicon.svg`** + **`favicon.png`** + **`apple-touch-icon.png`** — your own mark.
9. **`src/assets/css/tokens.css`** — palette tokens, both light and dark themes.

Everything else (layout, microformats, the garden RSS importer, the POSSE pattern) can stay as-is. The `CNAME` file and `.github/workflows/webmention.yml` reference `sebthecanadian.ca` explicitly — change those before deploying, or delete them if you don't need webmentions or a custom domain. Self-host or adapt: the codebase is yours.

Runtime floor: **Node 22+**, `npm install`, then `npm run build`. No other services required to build. Deployment is Cloudflare Workers (and GitHub Pages) via the included workflow; swap in whichever static host you prefer.

## Ops Notes

- **Hosting:** Cloudflare Workers static assets (free plan), deployed by
  `build-deploy.yml` with the repo secrets `CLOUDFLARE_API_TOKEN` and
  `CLOUDFLARE_ACCOUNT_ID`; it also answers at
  `sebthecanadian-ca.sebastian-lathangue.workers.dev`. GitHub Pages still
  builds from the same run as the fallback; the move back is under
  "Moving back to GitHub Pages" above.
- **Pull request previews:** with the same secrets, `pr-check.yml` uploads
  each pull request's build as a Cloudflare preview named `pr-<number>`,
  posts the link on the pull request, and deletes it when the pull request
  closes. Preview links are public, and kept out of search results.
- **DNS:** Cloudflare (Workers Custom Domains; www redirected by a rule)
- **HTTPS:** Cloudflare certificates, Always Use HTTPS, and HSTS from `src/_headers`
- **Garden:** https://cognitivearchitecture.ca/
- **Contact:** hello@cognitivearchitecture.ca
