# Changelog

Format:
- Dates in ISO format (YYYY-MM-DD)
- Focus on user-visible changes and structural milestones

## 2026-12-14 — CivCitDev reads as an idea, not a program

### Changed
- **The home and About openings describe the own-time work as
  experiments.** Both now say that on my own time I experiment with
  keeping data and AI on terms people control: a self-hosted homelab,
  scaffolds for governing AI agents (still in progress), and Ontario
  Tenant Tools. Neither says I run a civic-technology program any more.
- **Projects:** the page's description and opening line name Ontario
  Tenant Tools as the live project and CivCitDev as the idea behind it.
  In `_data/projects.json` Ontario Tenant Tools comes first and is the
  featured project, so it is the home Work row; CivCitDev's status is
  `idea`, which shows as a plain badge.
- **Now:** "keeping CivCitDev moving" becomes "tending Ontario Tenant
  Tools".
- **Two new identity tags: data sovereignty and self-hosting.** They sit
  after civic tech, which stays, in the home tags, the site description,
  `llms.txt` and the README. The sharing image still reads data
  governance, information architecture, civic tech: still true, so it was
  not redrawn.

## 2026-12-14 — The case-study converter keeps figure scripts out of the page

### Changed
- **`scripts/story-to-case-study.py` writes a story's figure script to its
  own file.** It goes to `src/assets/js/case-studies/<slug>.js`, and the
  page body ends with the two deferred tags the case studies carry now:
  the figure script, then `case-study.js`. The body opens with the
  one-line `story-js` script. A figure file already in the site is never
  overwritten, because both carry edits the stories don't have; the new
  one is written beside the body as `<slug>-figures.js` to compare by
  hand. No page changes: neither story has been re-converted.

## 2026-12-11 — The domain moves to Cloudflare

### Changed
- **sebthecanadian.ca and www are now served by Cloudflare.** Both are
  Workers Custom Domains, listed under `routes` in `wrangler.jsonc`, so
  each deploy keeps them attached. `www` is forwarded to the main address
  by a redirect rule in the Cloudflare zone, as GitHub Pages did. GitHub
  Pages still builds as the fallback.
- **Zone settings for the move:** Always Use HTTPS on; Email Address
  Obfuscation off, so `mailto:` links stay as written; Bot Fight Mode off,
  so feed readers, webmention tools and the daily domain check get through.
- **Docs:** the README's DNS section now describes the live setup and
  the steps to move back; the colophon, CLAUDE.md and the copy guide say
  where the site is served from.

## 2026-12-11 — Cloudflare hosting, side by side with GitHub Pages

### Added
- **A Cloudflare Workers copy of the site.** `wrangler.jsonc` serves the
  built `_site/` as static files, with the site's own 404 page for missing
  addresses and the same trailing-slash behaviour as GitHub Pages.
  `build-deploy.yml` deploys it after each build, once the secrets
  `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` exist. It runs beside
  GitHub Pages: a Cloudflare failure never stops the Pages deploy, and the
  domain keeps pointing at GitHub Pages until it is moved.
- **Response headers** in `src/_headers` for the Cloudflare copy: HSTS for
  a year (no preload), a policy header that refuses framing (the one thing
  the meta-tag policy can't do), nosniff, a referrer policy, a permissions
  policy, a day's caching for stylesheets, scripts and images, a month for
  fonts, and noindex on the workers.dev addresses.
- **A preview link on every pull request.** `pr-check.yml` uploads the
  branch's build as a Cloudflare preview, posts the link on the pull
  request, updates it on each push, and deletes the preview on close.
  Forks and Dependabot pull requests get the checks without a preview.

## 2026-12-11 — Small fixes from the December review

### Changed
- **Screen readers no longer read the home page's hidden h-card aloud.**
  The site address and "Canada" under the name are kept for microformat
  parsers but marked `aria-hidden`, so a screen reader goes from the
  location line straight to the opening paragraph.
- **The home page's Work list shows one CivCitDev row.** civcitdev.ca
  currently forwards to Ontario Tenant Tools, so both rows led to the same
  page. The list now shows featured projects only; Ontario Tenant Tools
  stays on Projects and in the opening paragraph.
- **The sitemap gives dates for single-file pages.** Posts give their
  updated date, else their published date; Markdown pages and the case
  studies give the date git last changed them. Index pages built from
  collections or data (home, Writing, Projects, Résumé) still give none.
- **New notes get whole-word addresses.** The Publish Note action cut
  addresses at 60 characters mid-word (".../a-private-trainin/"); it now
  cuts at the last whole word. Published addresses are unchanged. Paste
  `tools/drafts/publish-note.js` into Drafts to pick this up.
- The webmention workflow no longer announces `/now/`, which only forwards
  to the home page.

## 2026-12-01 — security.txt back, and the daily check watches more

### Fixed
- **`/.well-known/security.txt` is published again.** It had returned 404
  since the 2026-11-11 upgrade of `upload-pages-artifact`, which stopped
  including dot-folders by default.
- **HTTPS is enforced again** (a GitHub Pages setting, turned back on the
  same day; it was off).

### Changed
- The daily Domain Check now also fails if `http://` stops redirecting to
  `https://` or if `security.txt` stops serving. Since the 2026-12-11 move
  the redirect comes from Cloudflare's Always Use HTTPS setting.

## 2026-11-20 — How a page has grown

### Added
- **Versions of evolving posts.** A post with two or more dated Revisions
  lines now shows "How this page has grown" before its Revisions, and each
  version has its own page (`/writing/<slug>/v1/` and on) showing the post
  as it stood then, with what changed since the version before marked.
  Built from the site's git history at build time; old versions keep the
  figure styles they had.
- **"Reading power, sphere by sphere" gets its second version**, "What it
  could change".

### Changed
- The pull-request check builds with full history and runs the new unit
  tests (`npm test`).

## 2026-11-20 — Reading power, sphere by sphere

### Added
- **A new evolving post, "Reading power, sphere by sphere".** It sets out
  the spheres ledger as information architecture: where the idea came
  from, six overlapping spheres, the controller and resident tests, and the
  evidence trail, in three pen + pixel figures. It is marked in progress
  and shows no results yet.

### Changed
- `docs/updating-copy.md` explains how to change a post that has figures
  and how to publish work that was built on a branch. `docs/brand.md` and
  `docs/pen-and-pixel.md` now count this post's print rules.

## 2026-11-09 — A quieter surface

### Changed
- **The seasonal under-glow, the card gradient and the paper grain are
  retired.** Project cards, the Now panel and About's résumé hand-off are
  now one flat framed box: a hairline border, the shared corner, a flat
  panel fill, no shadow. Hovering a card turns its border the accent colour;
  it no longer lifts. The page behind is flat parchment in light mode and
  flat charcoal in dark. The seasons still shift the Now pulse and text
  selection.
- **The shortcuts dialog is a plain tinted sheet.** The page behind it is
  tinted but no longer blurred, the dialog has no shadow, and it takes the
  same panel fill and padding as the other boxes.
- **The boxes and chips inside figures take the site's small corner**, and
  the figure panels in "Down and Out, revisited" pad the same on every side.
- **Small labels are one thing.** Eyebrows, section labels, table headers,
  figure titles, the shortcuts dialog's title and the webmention heading now
  share one size, weight and letter-spacing. Labels that head a section stay
  the accent colour; labels that name a box or a table are grey. The
  "in progress" pill and the project badges are now one family too: same
  size, padding, border and corner, each in its own state's colour.
- **Directory rows are easier to read**: the rows on the home page, in the
  Writing room and on the tag pages, and the "All writing" link, go from
  13px to 14px.
- **The home page's opening lines up with everything below it.** The mark,
  the name, the line and the topics now start on the same left edge as the
  text, and the name sits the same distance under the header as every
  other page's title.
- **The lines under the header and above the footer are the width of the
  text**, no longer wider than it, and the first menu word starts on the
  same edge.
- **One rhythm on every page.** A page's title sits the same distance above
  its first content everywhere (Projects, Uses and Links had a larger gap); a
  section label now sits the same 16px above its list everywhere (closer on
  the home page, a little further off in the Writing room and the Now
  panel); and the last thing on a page sits the same distance above the
  footer on every page.
- **The colophon's design line no longer names the retired glow**: the
  accents it lists are moss and lichen.

### Fixed
- **In dark mode, panels sit above the page again.** The grain had lifted
  the page to the panel's own colour, so the Now panel and the cards did not
  stand out from it.
- **The shortcuts dialog's Close button is centred**, under the switch and
  the line above it.
- **The shortcuts dialog keeps its rounded corners when it opens.** The
  focus ring no longer tightens them.
- **The home page no longer scrolls sideways on a very narrow phone**: a
  long web address in the Work list now breaks onto a second line.
- **The footer's "last built" line now clears the contrast floor.** It had
  been faded below it (3.8:1 on light parchment); it now takes the plain
  grey of the rest of the footer.

## 2026-11-09 — About's link preview in one voice

### Changed
- **About's description, the sentence link previews and search results
  show, ends "and how to get in touch"** instead of "and how to reach me",
  so it no longer starts in the third person and ends in the first.

## 2026-11-07 — A colophon page, and About as a portrait

### Changed
- **"How this site is built" has its own page, `/colophon/`.** It is the
  same address the old redirect used, so old links still land, but it is now
  a real page with the `S·L` stamp and a `colophon/` eyebrow, and it is in
  the sitemap. The Stack, Hosting and deployment and Design approach
  sections moved over as they were, including the sentence about what the
  site keeps (and doesn't) about a visit. It opens with one line saying what
  the page is.
- **About reads as a portrait again.** The section on how the site is built
  left, Contact moved up to sit right after the résumé hand-off, and a
  single line at the end points to the colophon.
- **The "this page rendered" line on About is gone.** It showed the build
  date, which read as a date for the writing.
- **The footer links to Colophon**, after Links.

## 2026-11-07 — The title block on every page, a table style, and small text a size larger

### Changed
- **Posts, the keyboard page and the 404 now open with the `S·L` stamp and
  an eyebrow** (`note/`, `post/`, `keyboard/`, `404/`), like About and the
  other pages. The résumé and the tag pages now draw the block from the one
  shared include instead of their own copies.
- **Tables have a style.** The keyboard page's tables had almost no padding;
  they now have hairline rules, room in the cells and mono uppercase
  headers at 600. Tables that already carry their own class (the case studies'
  register) are left alone.
- **A post's closing block (the author, permalink, webmention and
  all-writing lines) lines up with the text column** instead of sitting a
  little in from it, and no longer has extra space below it.
- **The résumé's photo sits a little further below the `S·L` stamp line.**
- **Row meta and the in-progress pill move to 12px** (they
  were 10 to 11px). The tracked uppercase labels and the footer wordmark
  stay at 11px.
- **`docs/brand.md` and `docs/pen-and-pixel.md` are level with the site
  again.** brand.md now lists every colour token the stylesheets use
  (`--link`, `--visited`, `--code-bg`, `--wash`, `--surface`), the fluid
  heading sizes, the 12px floor for small text, the stamp at 600 on every
  title block, the table style, the résumé's year-only dates, and the
  contrast floor at about 4.9:1; pen-and-pixel.md records that a figure may
  carry a local key beside the standing ones.

### Fixed
- **"Down and Out, revisited" prints its figure marks in the light ink**
  from dark mode too (they printed in the pale dark-mode ink). Unused
  garden-portal styles are gone.

## 2026-11-06 — A content security policy and safer webmentions; the résumé's print button and mark

### Changed
- **Tag links on a post are underlined** (a faint rule-coloured line), so they
  read as links by more than the leading "#".
- **The Now panel's live dot pulses five times on arrival, then rests**
  (about 12 seconds) instead of pulsing for as long as the page is open.
- **The résumé's print button, now labelled "Print or save as PDF", only
  appears when it works.** It is rendered hidden and a small script
  (`print.js`) shows it and opens the print dialog. With JavaScript off
  there is no button that does nothing; the browser's own print menu still
  makes the PDF.

### Fixed
- **The mark at the end of a printed résumé now prints.** The print
  stylesheet cleared every background, the mark's included; it is now left
  out of that rule.

### Security
- **Every page built from the base layout carries a Content-Security-Policy**
  (in a meta tag, since GitHub Pages cannot send headers; the two redirect
  stubs, `/now/` and `/colophon/`, have no layout, scripts or images). One
  way I've set it: scripts only from this site plus three small inline
  scripts allowed by hash (the theme script, and the case studies' audience
  and `story-js` lines); images, fonts and styles from this site, with
  `data:` images for the paper grain; no outside connections, frames,
  plugins or form targets. Editing any of those three inline scripts means
  updating its hash in `base.njk`, where a comment says how.
- **A referrer policy** (`strict-origin-when-cross-origin`): sites linked
  from here see the domain a reader came from, not the full page address.
- **Webmentions are filtered before they show.** A received mention's links
  are kept only when they are plain web addresses (`https://` or `http://`),
  the sender's name is capped at 80 characters, both links carry
  `rel="nofollow ugc"`, and the sender's avatar is no longer shown, so a
  mention never loads an image from someone else's server. The legacy
  pingback link is gone from the page head.
- **The "Send Webmentions" workflow runs after each push or manual deploy**
  (not the daily rebuild) instead of on changes to `.html` files (which the
  site's Markdown never produced, so it had stopped running), and its token
  has no permissions.
- **Dependabot** (`.github/dependabot.yml`) opens a pull request once a month
  when an npm package or a GitHub Action the site uses has a newer version.
- **The build checks the policy's script hashes.** `scripts/csp-check.js`
  runs after Eleventy in `npm run build` and fails it when an inline script
  has no matching hash in the policy (it prints the one to add) or the policy
  lists a hash no script uses, so an edited script stops the deploy instead
  of silently not running on the live site. It also fails on any inline
  event handler (`onclick=` and the like), which the policy would block.

## 2026-11-06 — Richer search and sharing data; tag pages kept out of search

### Changed
- **The Person data says more.** The home page, About and the résumé now
  declare the same person (one identifier), with the other names Seb goes
  by, the portrait, what he knows about, and Toronto as a structured
  address. LinkedIn joins Bluesky, GitHub and ORCID in the profile list, so it
  also appears in the head's `rel="me"` links and the contact row under
  Write on the home page. The email is not in the structured data.
- **Posts and case studies carry fuller Article data.** Each has an image and
  a main-page address, and the author points at the same person. The case
  studies now have an Article block that uses their own "practice piece"
  description.
- **Share cards say how big they are and what they show.** Each page's card
  tags now carry width, height and a one-sentence description. Only posts are
  labelled articles; every other page, tag pages included, is a website.
- **Tag pages are out of search.** One way of settling it: readers can still
  use them, but they carry `noindex` and stay out of the sitemap. The
  other way, listing all five, is two edits if that changes: add
  `addAllPagesToCollections: true` under the pagination and remove `noindex`.
- **The feed gives native posts a published date**, and a garden entry with no
  excerpt no longer repeats its title as a summary.

### Fixed
- **The `/now/` and `/colophon/` redirect pages** are marked `noindex` and
  have a viewport tag, and `/now/` names the home page, not a fragment, as its
  canonical address.

## 2026-11-06 — The case studies read without JavaScript; their figure scripts move into files

### Changed
- **Each case study's figure script lives in its own file** under
  `src/assets/js/case-studies/`, loaded deferred, so the story pages carry no
  inline figure code and the shared case-study script no longer blocks
  rendering. One way of preparing for a stricter content-security policy.
- **Each case study has its own social card**, and the site's two cards now
  carry the current words: the specialty line on the default card, the
  writing card no longer names the garden.
- **The case-study descriptions name their discipline**: information
  architecture for the front-door story, data governance for the
  use-case-life story.

### Fixed
- **The front-door crosswalk reads without JavaScript.** A static list of
  the invented sections and the six categories, the current-state boxes and
  the find-it routes in the hero stand in for the drawings the script makes;
  the empty drawing, its key and the find-it tray stay hidden until the
  script runs.
- **Front-door's structure figure shows one part per step again.** A lost
  tag had kept the reference list on screen at every step (and in every
  phone copy) and pushed the design review outside the figure's frame.
- **Phone readers get the whole section nav.** Below 820px the section
  links wrap and the bar stops being sticky, so a section link lands on its
  heading instead of under the bar.
- **Register tables keep their headers for screen readers** at phone widths,
  and off-state tags leave the accessibility tree.
- **Use-case-life's heading names have their spaces back**; the notice
  outline reads as a named group and its arrows are hidden from screen readers.
- **Front-door's claims legend drops "unresolved"**; the "half" chip reads
  as the word with " the answer" for screen readers; decorative arrows are
  hidden.
## 2026-11-05 — Two figures on the home page; the stories move to their rooms; one specialty line

### Added
- **The join and the writing bed on the home.** Two small figures, drawn
  in the site's marks (dashed, hatch, solid, moss), with no script and no
  image. The join sits after the lede and shows a governed path beside an
  ungoverned one. The bed sits under Writing and is generated from the
  writing collection: every piece is a chip grouped as `notes/`,
  `essays/` or `evolving/`, marked by its stage, with the newest in moss.
  A stage that is not set says so ("stage not set") instead of guessing.
  The home carries the two figures and no story. Under the lede there is
  also a line for what I'm open to (`openTo` in `_data/site.json`); it
  renders nothing until the sentence exists.
- **The Writing room has a landing.** How writing works here (a note
  shown as a first pass, reworked, settled), the newest three, then the
  index grouped by type, split by year when a group spans more than one.
  A slot for "earlier notes stay in the garden" is built and switched
  off (`_data/writing.json`, `show: false`).
- **About opens with the join in three steps**, the system, the people,
  the governed path, each with one sentence.
- The pieces behind it: two includes (`fig-join.njk`,
  `fig-writing-bed.njk`), one stylesheet (`figures.css`, loaded on `/`,
  `/about/` and `/writing/` only), one data file, one data key, and two
  filters in `eleventy.config.js` (`groupWriting`, `pluralPieces`). The
  old `writingRecent` collection is gone; only the old home block used it.
- The design and the plan are kept in `docs/superpowers/specs/` and
  `docs/superpowers/plans/`.

### Changed
- **The words (audit Phase 4).**
  - One specialty line, in one order (data governance, information
    architecture, civic tech, Toronto), on the home hero, About, Projects
    and `llms.txt`; the home title is "Seb Lathangue — Seb (the Canadian)" (the page
    sets "Seb Lathangue"; the layout appends the site name).
  - The site description is one sentence.
  - The résumé gets a row in the home's Write block, with a next-step
    line at the end of each case study and each post.
  - The Projects lede says what the two kinds of work are; the heading
    "All Projects" is now "Projects, elsewhere", and each project card
    shows its hostname with an arrow.
  - The garden is described as the older, secondary surface in the machine
    files (`llms.txt`, `stranger.txt`, the feed's subtitle) and in the
    Links note.
  - Stages on every piece: the two posts that had none now have one.
  - One address: `hello@cognitivearchitecture.ca` is the résumé's email,
    and the structured data, the page comment, the console message and
    the feed no longer carry an address of their own. Every mailto link
    stays.
  - The honest sentence about visitors: the site "keeps no record of
    anyone who visits", and says what your own browser remembers.
- **The home is reordered**: hero, lede, the open-to line (when set), the
  join, Work, Writing, Now, Write. The in-progress piece no longer sits
  in Work; it is in the bed under `evolving/`.
- **The in-progress and active pills are amber with a ◆**, the word beside
  it.

### Decided
- D1, D2, D4 and D8 at their defaults (one specialty line, the home title,
  the next-step lines, one address).
- D3 (the open-to sentence) still empty; D14/Q1 (what happens to the
  garden) still open, the slot built and off.

## 2026-11-05 — Fonts that hold their space, images at the size they are shown

### Changed
- **The brand fonts weigh less and start loading sooner.** IBM Plex Mono is
  subset to Latin (plus ✓); the unused Mono Italic is gone; the `S·L` stamp
  is set at 600 so it no longer pulls a bold file for two letters; the two
  faces every page needs are preloaded. Font transfer on `/writing/` is
  about 130 KB, down from about 245 KB.
- **Text should jump less when the fonts land.** While a brand font is still
  downloading, the stand-in system font (Arial or Roboto, Georgia or Noto
  Serif, Courier New) is adjusted to take up about the same space.
- **Three images re-exported for the size they are shown at**: the résumé
  photo and the About portrait as WebP with `srcset`, the 404 picture as a
  smaller WebP for now (the files add up to about 62 KB, down from about 490 KB). The
  404's native-cell export waits on the source art.
- **The theme switch has its slot from first paint**, so the header does
  not shift when the script adds it.
- `docs/brand.md` → Type records the subset and the fallback metrics.
## 2026-11-05 — Dates, no-JS figures, reflow and layout stability

### Fixed
- **Page dates are right again.** The deploy fetches the full git history,
  so each page's "Last updated" comes from its own history rather than the
  day of the deploy, and the sitemap's `lastmod` is only written from
  authored dates.
- **The front-door figures' step sections read without JavaScript.** The
  Crosswalk and Structure sections show in full and the script-only
  controls are hidden. The hero menu, the current-state sketch and the
  crossmap are drawn by the script and still wait for a static copy, which
  touches the stamped page.
- **Faded figure text stays readable.** Inactive steps dim to 0.9, which
  keeps their text above the 4.5:1 contrast floor.
- **The home page reflows at 320px.** A long email in an index row no
  longer pushes the page sideways.
- **The page no longer shifts when the fonts arrive.** The column width is
  `49.57rem`, the width it already has once the fonts load, instead of a
  unit that depends on the font.
- **Buttons have a visible border**, the same muted one as the theme switch.

### Added
- **`scripts/site-check.js`** (`npm run check:site -- <url> <out-dir>`): one
  way to run the first three items of the list in `docs/brand.md` →
  "Before shipping a visual change": desktop and phone, light and dark,
  JavaScript off, with screenshots, and a fail when a case-study figure is
  empty without JavaScript. It needs Playwright on the machine that runs
  it.
- The case-study converter's `--marks` mode regenerates only the marks
  stylesheet (`case-study-marks.css`), so a CSS-only fix does not touch the
  story.
## 2026-11-05 — Keyboard shortcuts can be switched off

### Added
- **A "Keyboard shortcuts" switch** in the `?` dialog and on `/keyboard/`.
  Off turns every single-key shortcut off, including `?`; the choice is
  remembered in this browser. It is the same switch control as the theme one
  (WCAG 2.1.4).

### Changed
- Keys pressed with Ctrl, Cmd or Alt are no longer shortcuts, so Ctrl+G /
  Cmd+G (find) no longer starts a `g` chord.
- `docs/brand.md` → Behaviour records the rule.

## 2026-10-29 — The writing pipeline gets a home

### Added
- **`docs/writing-pipeline.md`**: the record of how writing moves from
  Drafts to the site, and later to the garden and the private vault:
  principles, the three rooms, a process map, decisions, the next round and
  open questions.
- **`tools/drafts/`**: the Publish Note action's script (v1.2, warning
  words kept in Drafts and not in the code), now kept here as the canonical
  copy, with install and token notes.
- **`CLAUDE.md`**: orientation for Claude Code sessions: working rules,
  source of truth, where things live, how to build and check.

### Decided
- **The pipeline's open questions, answered** (in `docs/writing-pipeline.md`):
  archived drafts are kept 30 days, with `published` exempt; the old
  `work` drafts go with the sweep; a note can be adopted by its title;
  Bluesky posts use the first sentences plus the link. Which garden folder
  seeds land in is deferred.

Nothing on the site changes.

## 2026-10-28 — Writing comes home

### Added
- **Notes from Drafts.** A Drafts action publishes a note straight to
  `src/writing/` on `main` (`type: note`, `stage: seedling`). The first,
  "Ambiguity is a kind of debt.", went out this way.
- **A Writing block on the home page**, after Now: the three newest posts
  that aren't in progress, with "All writing →".
- **Type and stage on writing.** Index rows label each post by type
  (`note/`, `post/`) and lead the date with its stage; post pages show both
  in the meta line. A one-line key under the index explains the stages.

### Changed
- **Writing is back.** `/writing/` returns to the nav (between Projects and
  About) and to search engines, with its tag pages; the `g w` chord is back.
  The index now uses the home page's index rows instead of a plain list.
- **Writing lives here now.** `brand.md`, the README and the copy runbook
  no longer say writing lives off-site; the runbook's "Bringing the Writing
  section back" became "Publishing a note". Garden posts stay in the feed,
  linking out, for now.
- **"Hello, IndieWeb"** keeps its January text, with a dated note that
  writing now starts here.

## 2026-10-28 — A front door for "Down and Out, revisited"

### Added
- **"Down and Out, revisited" on the home page.** An evolving native post
  (`/writing/revisiting-down-and-out/`) re-examining my 2023 MA thesis in
  public. It was reachable from nowhere once the Writing section left the
  nav, so it now has a row in the Projects block (`writing/`, "in progress",
  "evolving post") and a line in the Now text. The row is driven by
  `inProgress: true` in a post's front matter, so later work-in-progress
  posts appear the same way, and drop off when the flag is removed.

## 2026-10-27 — Keyboard, theme switch, and the garden links come down

### Added
- **`docs/updating-copy.md`** — a step-by-step guide to changing the words
  on the site by hand: where each piece of copy lives, editing, previewing
  on a Mac, publishing, how GitHub Pages deploys and how to check it went
  live. Linked from the README's runbook section.
- **`docs/ux-audit-2026-10-27.md`** — the UI/UX audit behind this entry:
  findings with severity, the Safari keyboard diagnosis, the decisions
  taken, and what was left for later.

### Changed
- **The garden is unlinked for now.** While the writing is relaunched, the
  home page's garden block, the Garden entries under Elsewhere and in the
  footer, and the garden sentences on About, Uses and in the Now text are
  gone. The Writing section leaves the nav, the `g w` chord, the keyboard
  page, the 404 page and `llms.txt` with it. `/writing/` and its pages stay
  at their addresses, marked `noindex` and left out of the sitemap until
  the relaunch: `noindex: true` in each page's front matter, one line to
  delete per page to bring them back. The garden fetch, the feed, the
  résumé and the Cognitive Architecture project card are unchanged.
- **Keyboard navigation works in Safari.** Safari only tabs to text fields
  by default, and the site has none, so Tab reached nothing at all. Every
  link and button now gets an explicit `tabindex` at load
  (`keyboard-nav.js`), which Safari honours; no effect in other browsers.
  The keyboard page explains the Mac settings.
- **The `?` overlay is a real dialog.** Built as a `<dialog>` and opened
  with `showModal()`, so Tab stays inside it, the page behind is inert,
  Escape closes it, and there is a Close button for mouse and touch.
- **The theme switch has two states.** Light or dark, following the system
  until pressed; the choice is remembered in the browser and applied before
  first paint, so no flash. To a screen reader it is a switch named "Dark
  theme" that reports on or off and announces each change. `color-scheme`
  and the `theme-color` meta follow it. Recorded in `docs/brand.md`.
- **Small accessibility fixes.** The hidden h-card URL on the home page no
  longer takes keyboard focus; `<main>` is focusable for the skip link;
  heading anchors are fully visible when focused; link hover in light mode
  keeps the link colour and puts the amber in the underline (amber text on
  parchment is 3.3:1); the nav marks Projects current on case-study pages;
  footer links no longer open new tabs; the external-link arrow is hidden
  from screen readers; images declare their size so text does not jump;
  the switch border is clearer and it stays right-aligned on phones.

## 2026-10-27 — "A use case has a life", in the case-study room's look

### Added
- **Second case study, stamped:** "A use case has a life"
  (`/projects/use-case-life/`), self-test answered by Seb, all "no". It uses
  the same look as the live front-door page: heavy Fraunces headline, moss
  chapter H2s at display size, flat framed figure panels.

### Changed
- **Pen + pixel in this story's figures:** the self-assessment gate (solid for
  self-assessment, hatch for expert review), the said/worked-out columns
  (solid and dither) and the architecture status chips (solid, ruled, dashed)
  carry meaning by mark instead of colour. Numbered step markers are ink, with
  moss on the step you're reading.
- `docs/brand.md` records the case-study room's own composition (heading scale
  and flat panels), with the live front-door page as the reference.

## 2026-10-26 — The home page leads with the work (with Design v4)

### Changed
- **Work first.** The home page now runs hero, lede, Projects, Now, the
  garden, Elsewhere. Projects (case studies, then projects) moves above Now
  and the garden, so the writing, which lives off-site, follows the work.
- **Case studies on the home page.** The Projects index lists them first: a
  `study/` row per page tagged `case-study`, marked "practice piece". Before,
  they were reachable only from the Projects page.
- **Design v4 (from #22).** The home page opens with an arrival hero (the
  mark, the name in Fraunces as the `h1`, one line in the display face) in
  place of the mono identity line; every h-card microformat is kept. About is
  narrative-first, with a framed hand-off to `/resume/` instead of the
  embedded CV.
- **The mark is inline** (`mark.njk`) in the hero, so it follows the site's
  theme toggle; an `<img>` of `favicon.svg` could only see the system
  setting and would have shown the violet sprig on charcoal.

## 2026-10-26 — A lavender sprig for light mode

### Changed
- **The mark is now duotone, like the accent.** In light mode the pixel
  conifer becomes a lavender sprig: three spikes on the same 12-cell grid,
  with violet florets, lilac highlights and the conifer's forest-green
  stems. Dark mode keeps the conifer in fern. `favicon.svg` holds both and
  switches with the browser's colour scheme. The PNG favicon, the touch icon
  and both OG cards, which serve both modes, now carry the sprig, drawn with
  whole-pixel cells and a margin. `scripts/generate-og.py` draws the sprig;
  `docs/brand.md` records the rule.

## 2026-10-26 — Pen + pixel, and the first case study

### Added
- **`docs/brand.md`** — the current brand rules on one page (colour, type,
  identity marks, surfaces, figures, behaviour, pre-ship checks), with
  precedence over the older design docs. README's design summary and the
  original brief now point to it.
- **Pen + pixel** (`docs/pen-and-pixel.md`). Colour on this site is weather,
  so figures carry meaning with marks instead: solid for recorded data, pixel
  dither for machines and AI, pen hatching for human judgement, ruled lines
  for documented sources. Four `--mark-*` tokens in `tokens.css`, drawn in
  `--ink-soft`. Inside figures only, always beside a word.
- **Case studies.** A `case-study.njk` layout and a scoped stylesheet
  (`case-study.css`, `case-study-marks.css`, `case-study.js`) bring Portfolio
  Pudding scrollytelling stories into the site on its own tokens and
  self-hosted fonts. Figures stay readable without JavaScript, and the claims
  register stacks on phones. `scripts/story-to-case-study.py` converts a story.
- **First case study:** "One front door for data and AI"
  (`/projects/front-door/`), listed under a new "Case studies" heading on the
  Projects page. It won't build until its clearance record is answered and
  stamped.
- **Second case study:** "A use case has a life" (`/projects/use-case-life/`),
  a Responsible AI intake practice piece set at an invented college. It also
  waits on its self-test and stamp. Its script-built panel, notice and
  reassessment are pre-rendered in their default state so the page reads in
  full without JavaScript.

### Fixed
- Case-study figures: amber stays on borders and tints and the word beside it
  wears ink, so light-mode amber never colours text (it fails contrast).
  Applies to shared flag chips and ghost labels, so the front-door page gains
  it too.

### Changed
- `base.njk` takes an optional `pageStyles` list for page-specific stylesheets.
- `heading-anchors.js` leaves case-study headings alone (they have their own
  section nav).

## 2026-10-26 — Portfolio clearance gate

### Added
- **Case-study publishing gate.** `scripts/portfolio-check.js` runs at the
  start of every build. Each case study (anything under `src/projects/`, or
  tagged `case-study`) must carry a complete clearance record, show the
  practice-piece note, contain no blocked term, and be unchanged since it was
  last reviewed and stamped. No two case studies may share an invented
  organization or sector. The rule it enforces, and how to publish a case
  study, are in `docs/portfolio-clearance.md`.
- **Hashed term list** (`portfolio/terms.json`). Terms are stored as hashes, so
  the list doesn't publish the names it guards.
- **`clearance-note.njk`**, the practice-piece note every case study shows, and
  `npm run check:portfolio` to run the check on its own.

## 2026-07-23 — Design v3 (one voice, many rooms)

Answer to Seb's verdict on design-v2 — "too simple and repetitive." The
diagnosis: v2 shipped the pitch's *subtractive* half (nav collapse,
monospace, palette, index-table home) but skipped its *compositional* half,
shipped utility classes with no call sites, and propagated the home page's
index-table to every page — repetition by construction. v3 keeps the voice
absolutely and gives every page its own composition. Execution of
`docs/implementation-plan-design-v3.md`, one commit per phase.

### Added
- **Title-block system** — a new `masthead.njk`: the pitch's Move 05 `S·L`
  section stamp (built as a text span, not an asset), an eyebrow label, and
  the page `h1`, above every page. The single biggest antidote to
  "repetitive" — most pages previously opened with a bare `<h1>`.
- **The garden gets its own weather** — garden sections on `/writing/` and
  the home page render as a scoped `.panel--night` forest-at-night block in
  both themes: diegetic (the garden *is* the forest at night), bounded
  punctuation, never a hero. It re-declares the shipped dark-theme tokens
  locally, so every child restyles with zero new contrast pairs to audit.
- **Resume finish** — ruled uppercase section headers + tabular-num dates,
  the pitch's resume spec, unshipped until now.
- **Footer wordmark** — the pitch's mono wordmark ("S·L © … · seb the
  canadian"), printable per the pitch's footer·print·cli assignment.
- **Per-post OG card** — `og-writing.png` in the site's pixel dialect
  (conifer + wordmark), with a committed generator `scripts/generate-og.py`.
- **Ornament layer (Phase 8)** — the pitch's visual devices, adopted at the
  owner's request for more visible design: corner-bracket "field notebook"
  frames (`corners.njk` + `.frame`/`.corner`) on the Now panel, the garden
  night-block, and project cards; the woodcut portrait as a framed `.stamp`
  with an `SL · 2026` caption; numbered section tags (`01 Now … 04 Contact`)
  on the home page; the revived pixel moss-divider between home sections; new
  `--bg-alt`/`--ink-soft` tokens + a `.panel--alt` framed-panel treatment; a
  fine paper-grain texture layered behind the forest-floor pattern; and amber
  link-hover (the pitch's `a:hover`).
- **Polish pass (Phase 9)** — refine the execution toward "polished but still
  hand-coded," at the owner's request. Self-hosted **Fraunces** (a warm
  old-style serif, variable, 67 KB) becomes the display face for the h1–h3
  heading tier; IBM Plex Mono stays for body, labels, code, and every
  terminal device. Soft layered shadows + a hover lift on cards + eased
  transitions (`--shadow`/`--shadow-sm`/`--ease` tokens); softer, consistent
  corner radii; a subtle top-lit gradient on framed panels; more generous
  line-height; and calmer terminal labels (larger, less letter-spacing).
- **Type system, dates, fluid scaling (Phase 10)** — three deliberate
  families: self-hosted **Atkinson Hyperlegible** (Braille Institute, maximal
  legibility) for body & UI text, **Fraunces** for display titles, and IBM
  Plex Mono kept only for code and the data/terminal devices (index rows, the
  `S·L` stamp, the wordmark). The terminal cursor-blink after the name is
  **removed**. Every displayed date now uses one canonical format via a new
  `humanDate` filter ("24 Jul 2026") — index rows, post/footer stamps, and the
  "page rendered" line were three different formats before. Fluid type and
  gutters via `clamp()` (body, h1–h3, page padding, section rhythm) so the
  layout scales continuously instead of snapping at breakpoints.
- **Structure + voice (Phase 11)** — the home page now opens with a short
  philosophy lede (assembled from the owner's own About + résumé prose). The
  **About and Résumé pages merge**: `/about/` absorbs the full résumé
  (experience / skills / credentials / education) via a shared
  `resume-body.njk` include, so the two pages render from one source; primary
  nav becomes **Home · Writing · Projects · About** and the print-optimized
  `/resume/` leaves the nav, reached instead by a "Printable résumé" link on
  About (and a footer link). The **garden gets one coherent "portal"
  identity** — the same label + `cognitivearchitecture.ca ↗` affordance on
  both the home and `/writing/` night-panels, with a one-line framing on home
  about why the writing lives off-site — so the external door reads as the
  same place everywhere.
- **Home declutter (Phase 12)** — the front door had accumulated three
  overlapping separator systems (numbered `01–04` section tags, a pixel
  divider between every section, and corner frames on two blocks). Reduced to
  one: quiet eyebrow labels (Now / Writing / Projects / Elsewhere), generous
  whitespace, a single pixel divider under the lede, and just two
  distinguished blocks — the Now panel and the garden night-panel. The
  ornament vocabulary (corners, dividers) stays on the interior pages where it
  isn't competing with itself. The home's "Writing" block (a lone native-post
  row under a Writing heading) was then removed and the garden promoted to its
  own standalone block — the garden is the writing presence on the front door;
  native posts live on `/writing/`. Finally, the content cards were unified to
  one look: project cards, the Now panel, and the garden panel now share the
  same hairline border, radius, padding, and soft shadow, with the same warm
  top-lit gradient on the light cards and the garden as the dark variant;
  corner-brackets dropped from project cards (they stay on the portrait
  stamps, which are image frames, not content cards). Then, so the cards read
  identical in dark mode too, the garden's dark "night" treatment was retired
  entirely (its identity now rides on the `.garden-portal` label, not a dark
  background) and every card gained a shared **under-glow** — a soft lavender
  cast in light mode, lichen green in dark — via one `--glow` / `--card-shadow`
  token pair, so all content cards glow the same way in both themes.
- **Cleaner editorial backgrounds** — the speckled pixel `forest-floor`
  texture is gone (asset deleted); the page now carries only a whisper of
  fine paper grain. Dark mode moves off the saturated `#0f1a14` forest green
  to a **neutral charcoal** (`#16171a`, with a matching card shade and neutral
  borders) — the forest identity now lives entirely in the accents (moss,
  lichen glow), not the background. `theme-color` meta + the "forest at night"
  doc references updated to match.
- **Natural forest green accents** — the `--moss`/`--link` greens were too
  teal/seafoam (the old light `#3f7a5f` actually failed AA on cards at 4.08).
  Retuned to a warmer, deeper natural green — light moss `#3a6330`, dark moss
  `#7aa85f` (fern), with matching links — every pairing now measures ≥5:1.
- **Duotone accent** — each mode's highlight now matches its card under-glow:
  light mode shifted from green to a deep lavender/violet (`#5b3fa3`, matching
  the lavender glow), dark mode keeps a slightly darker fern green (`#6f9d52`,
  matching the lichen glow). Every accent pairing measures ≥6:1. (The
  `--moss`/`--link` token names are now legacy — in light they resolve violet.)
- **Real portraits** — the woodcut placeholder is replaced by two owner-supplied
  images, each given a treatment fit for its medium: the **résumé** leads with a
  photographic headshot set (rounded frame + soft shadow, stacked above the
  identity) for a professional-but-human read; **About** uses an updated
  pixel-art portrait, clipped to a clean circle. The woodcut-era `.stamp`/corner
  chrome (and `corners.njk`, `seb-stamp.jpeg`) are retired as now-unused.

### Changed
- **Moss H2s site-wide** — `h2` is now 1.35rem / 600 / `--moss` (pitch type
  specimen), a second colour voice on every content page. The resume's
  section headers override this with their own ruled-label treatment.
- **404 home link** — now `~/ home`. The pitch's identity table specified
  ⌂ (U+2302), but IBM Plex Mono has no such glyph; `~/` is the terminal's
  own home symbol, pure ASCII, and stays in-family.
- **Application pass** — every shipped class is grep-verified to render on a
  real page, closing v2's dead-class failure; the two `/writing/` section
  headings adopt `.eyebrow`.

### Notes
- Two scoped deviations from the plan, both recorded: the `.masthead` rule
  neutralizes the global `header` layout rule (it is a nested header), and
  resume headers ship at 0.7rem not the plan's 0.6rem (a 9.6px header sits
  below the sub-12px floor the BACKLOG flags; accessibility is a hard
  constraint).
- Owner-gated copy (Now-block voice, philosophy-in-home-copy) untouched.
- Amber link-hover is a conscious accessibility trade-off: amber on
  parchment is ~3.3:1 (below AA for text), but it is a transient hover state
  with the underline retained, and the resting link colour is AA. Flagged on
  the BACKLOG contrast watch-list; swap to a darkened amber if strictness is
  preferred.

## 2026-07-23 — Design v2 (Move 05 closed · repairs · filtered borrows)

Execution of the PR #17 design-review thread, reconciled to post-#18
main via `docs/implementation-plan-design-v2.md`. Finishes the last
unshipped move of the approved pitch and adopts the external patterns
that survived the compatibility filter; six incompatible patterns are
recorded as declined in BACKLOG, not silently dropped.

### Added
- **Pixel-conifer identity mark** — favicon (theme-aware SVG +32px PNG),
  apple-touch-icon, and the og-default card mark, replacing the interim
  maple leaf. Drawn on the 404 page's 12-cell pixel dialect; the Move 05
  rule (woodcut = human scale, pixel = system scale, tree not portrait)
  is now written into `DESIGN_BRIEF.md`.
- **Woodcut portrait on About** — human-scale (140px, floats left),
  mirroring the resume pattern. Home stays woodcut-free by design.
- **schema.org JSON-LD** — `Person` (home/about), `Article` (posts),
  `CollectionPage` (/writing/), from existing data only; tag pages emit
  nothing. Machine-second layer beside untouched microformats.
- **Editorial classes** — opt-in `.lede` and `.pull-line` (one live
  application in About), documented in `POSSE_POST_TEMPLATE.md`;
  `.eyebrow` trialed on the home Now heading in moss (amber text uses
  remain barred by the recorded contrast note).
- **Design docs** — PR #17's three design-reference reviews + fusion
  plan landed under `docs/`, task list superseded by the reconciled
  implementation plan.

### Restored
- **The pitch's two approved animations**, lost when their hosts left
  the DOM in the pitch-v1 sprint and garbage-collected in #18:
  cursor-blink on the identity name, live-pulse dot on the Now
  timestamp. Both honor `prefers-reduced-motion`.

### Changed
- Blockquotes gain a `--wash` background atop the moss accent border.
- `.identity .p-name` set at 1.25rem/600 — the front door's one
  deliberate typographic decision.

## 2026-07-14 — Finishing Pass (durability · correctness · freshness · cleanup)

Six-phase pass closing the gap between "designed" and "finished" after two
idle months. The organizing goal: the site must stop rotting when
unattended. Shipped as stacked branches (durability → regression fixes →
freshness → cleanup → feed/polish → content drafts + this runbook).

### Added
- **Daily rebuild cron** — `build-deploy.yml` now runs on a schedule
  (09:17 UTC) in addition to push + dispatch. Garden posts and webmentions
  refresh on the live site without commits — previously the site was frozen
  at its last deploy forever.
- **PR quality gate** — new `pr-check.yml`: full build + non-empty
  gardenPosts assertion + core-output existence on every pull request. The
  repo's first CI gate.
- **Garden in the Atom feed** — `feed.xml` is now a hand-rolled template
  (`src/feed.njk`) over a merged collection: native posts (full content) +
  garden posts (external entries), interleaved by date, capped at 20. It
  carried exactly one entry before; now it carries the body of work.
  `@11ty/eleventy-plugin-rss` dependency removed.
- **Data-driven Now block** — `_data/now.json` (`updated` + `currently`);
  the home block renders freshness via the previously-orphaned
  `tendedState` filter ("tended today" … "resting" … "fallow"). The old
  template hardcoded a date that had drifted 10 weeks stale.
- **README Maintenance runbook** — cron behavior, keep-last-good warnings,
  snapshot refresh, now.json updates, posting steps, renewal dates.

### Fixed
- **Keep-last-good data fallbacks** — `garden-rss.js` and `webmentions.js`
  previously overwrote their `_data/*.json` snapshots with empty data and
  exited 0 on ANY fetch failure: a transient outage would silently ship an
  empty site. Both now preserve the existing snapshot and emit a
  `::warning::`; garden-rss also refuses to clobber a good snapshot when a
  "successful" fetch filters to zero posts (upstream structure change).
- **Unstyled tag archives** — `/writing/tags/*` still emitted `.post-card`
  markup whose CSS was deleted in the pitch-v1 sprint; converted to the
  `.index-table` row pattern used everywhere else.
- **Double-branded home title** — `<title>` rendered "Seb (the Canadian).
  — Seb (the Canadian)"; a pageTitle guard now single-brands the home and
  keeps the suffix pattern on interior pages (applied to og/twitter too).
- **Post meta descriptions** — posts set `excerpt` but base.njk only read
  `description`; fallback chain is now description → excerpt → site.
- **`/404.html` leaked into sitemap.xml** — excluded from collections.
- **security.txt was RFC 9116-invalid** — missing `Expires:` added
  (2027-07-01; annual renewal noted in the runbook).
- **`.badge--beta` latent AA fail** — amber text (3.33:1 light) switched
  to `--ink`; amber border + tint carry the state.
- **Bluesky handle drift** — `resume.yml` and the POSSE template pointed
  at `sebthecanadian.bsky.social`; unified to the custom-domain handle
  `bsky.app/profile/sebthecanadian.ca` used everywhere else.
- **OG card carried the retired identity** — `og-default.png` (1.1 MB)
  still featured the skull monogram replaced by the maple leaf in PR #16,
  plus the trailing-period title. Regenerated from the site's own tokens,
  favicon geometry, and self-hosted IBM Plex Mono: 21 KB (−98%).

### Changed
- **Doc drift eliminated** — README (fonts, structure tree, favicon,
  gardenPosts framing, fork guide), about.md (fonts), POSSE template
  (native-post rendering), DESIGN_BRIEF (dated "superseded in part by
  pitch-v1" note; the signed-off contract itself is preserved).
- **head `rel=me`** — expanded from garden-only to all four profiles.
- **`shortDate` filter** — appends a two-digit year for non-current years
  so old garden entries can't masquerade as fresh.
- **Content drafts (owner-reviewed)** — refreshed Now prose, expanded
  links.md (+POSSE, Civic Tech Toronto, Eleventy, Tools for Conviviality),
  fuller uses.md (+NVivo, Day Job section) — drafted from repo evidence.

### Removed
- **Dead CSS** (~120 lines) — `.hero` + cursor-blink, live-pulse (dead-DOM
  since Now left the nav), `.garden-feature`, `.garden-activity`,
  `.tag-index`, `.profile-links`; `.theme-toggle` merged into the
  identical `.button` rule.
- **Unused tokens** — `--col`, `--bg-alt`, `--ink-soft`, `--surface-hover`;
  `--font-code` alias consolidated to `var(--mono)` everywhere.
- **Dead template code** — `resume.njk` "Currently" branch (key never
  existed; home Now owns it).
- **Orphan assets** — `seb-stamp-pixel.png` (523 KB), `pixel/monogram.svg`
  (idea logged in BACKLOG); `pitch-v1.html` (1.3 MB) moved to `docs/`.
- **Print noise** — kbd-hint, footer-meta, build-stamp no longer print on
  the resume PDF.

## 2026-05-02 — Pitch v1 Design Sprint (4 PRs)

Four-afternoon sprint applying pitch-v1's "Same soul, sharper edges" direction:
the design is now fully monospace, the nav has four doors, the home reads as
a terminal-style index-table front door, and the identity system is locked
to the woodcut on the resume. Shipped as PRs #11, #12, #13, #14. Pitch
reference: `docs/pitch-v1.html` (originally at repo root, `4bf9261`). Plan archived at
[`docs/pitch-v1-migration-plan.md`](docs/pitch-v1-migration-plan.md).

### Changed (Day 01 — tokens + type)
- **Token system renamed** — `--accent`→`--moss`, `--accent-secondary`→`--amber`, `--font-body`+`--font-heading`→`--mono`, `--border`→`--rule`, `--fg`→`--ink`. `--accent-dim` deleted. Names now describe the thing, not the role.
- **AA recalibration** — Light moss `#4a8c6f`→`#3f7a5f`, light amber `#e9d66b`→`#b07a0f`, light ink `#1a1a1a`→`#15201a`, dark amber `#d4c15a`→`#d9b24a`. All foreground uses clear WCAG AA on their respective backgrounds.
- **Body now monospace** — 15.5px / 1.62 line-height across the site. The "two-typeface" split is gone; `--font-code` aliases `var(--mono)`.
- **DRY refactor** — `--wash` derives from `--moss` via `color-mix`, so palette adjustments propagate without manual sync.
- **Docs synced** — `DESIGN_BRIEF.md`, `README.md`, and `favicon.svg` updated to the new moss/amber values.

### Changed (Day 02 — shell + nav)
- **Primary nav collapsed 6 → 4** — Home / Writing / Projects / Resume. Everything else moved to the colophon landmark.
- **Colophon footer** — Secondary nav renamed to `colophon` with `<nav aria-label="Colophon">`, absorbing About + Uses + Links + Garden + Email + RSS (six entries).
- **`/now/` folded into home** — `now.md` replaced by `now.njk` redirect to `/#now`; new `<section id="now">` block on the home page becomes the canonical Now anchor.

### Changed (Day 03 — home + writing)
- **Home as index-table front door** — Identity line + Now block + index-table (writing / garden / projects / contact) + footer. Hero illustration retired in favor of typographic structure.
- **`/writing/` leads with garden** — Garden activity is now the primary feed; native posts demoted to a lightweight list; tag archives moved to the bottom as a quiet "Browse by tag" line.

### Changed (Day 04 — identity + polish)
- **Resume portrait** — Pixel portrait swapped to woodcut (`seb-stamp.jpeg`). The pixel monogram remains in the site mark; the woodcut now carries the personal identity.

### Added
- **New tokens** — `--ink-soft`, `--bg-alt`, `--wash`, and `--col: 64ch` (canonical column width). (Day 01)
- **`shortDate` + `hostname` Nunjucks filters** — `shortDate` formats as `dd mmm` for the index-table; `hostname` extracts the bare domain from external URLs. (`eleventy.config.js`, Day 03)
- **Index-table component styles** — `.identity`, `.index-table`, `.index-row`, `.index-pill[--active]`, with mobile collapse. (Day 03)
- **`.tag-browse` + `.native-posts` polish styles** — Minimal CSS for the demoted writing-page sections. (Day 04)
- **`u-photo` on resume woodcut** — Pitch P5 IndieWeb addition; the visible portrait is now machine-readable as the canonical photo. (Day 04)

### Removed
- **`@view-transition` + smooth-scroll guard** — Both retired with the type pass; the site is now snappy by default. (Day 01)
- **`garden-section.njk`** — No callers after `/writing/` was rewritten to render garden inline. (Day 02)
- **`post-card.njk`** — No callers after the writing-list was demoted to a lightweight list. Orphan `.post-card` CSS rules removed alongside. (Day 03)
- **`.page-banner` rules** — Banner figures pulled from `/about/` and `/projects/`; the rule set is gone. (Day 04)
- **`<hr>` moss-divider mask-image** — `<hr>` now renders as a quiet 1px `--rule` line. The `dividers/moss-divider.svg` asset is preserved on disk but no longer referenced. (Day 04)
- **`@keyframes leaf-drift`** — Animation and its application removed. `.page-illustration` base CSS preserved (still in use on `/404/`). (Day 04)
- **Orphan asset files** — `banner-night.png`, `og-dark.png`, `project-placeholder.png` deleted from `src/assets/img/`. (Day 04)

### Fixed
- **`.index-pill--active` AA contrast** — Active-pill text was using `--moss` on `--wash` (4.17:1, AA-borderline). Switched to `--ink`, now 14.99:1. (Day 04 a11y follow-up)
- **`collections.writing | reverse | first` resolved to oldest** — The collection is already sorted descending by date in `eleventy.config.js`, so `| reverse | first` was returning the *oldest* post. Dropped `| reverse |` so `| first` resolves to the newest. Invisible at N=1; would have surfaced the wrong post on the home as soon as a second native post landed. (Day 03)

### Deferred
- `og-writing.png` (1200×630 from pixel portrait) for `/writing/<slug>/` `og:image` — falls back to `og-default.png` for now.
- Visible woodcut promotion to home + about — pitch P5 implies; Day 04 stuck to the resume-only swap.
- Monogram inline at section starts — pitch P5 detail, not yet wired.
- `--rule` border contrast at WCAG 1.4.11 strict reading (light 1.39:1, dark 1.48:1) — soft fail; structural redundancy via spacing. Revisit if low-vision feedback surfaces.
- `--amber` text on `--bg` light (3.33:1) — currently no active text use; flag for future.
- Live-pulse CSS targets dead-DOM selector (`nav a[href="/now/"]::after`) — harmless after `/now/` was folded into home, but cleanup-eligible.
- `_data/gardenPosts.json` cache-preserve-on-fetch-failure logic in `garden-rss.js` — currently overwrites with empty on failure.

---

## 2026-05-01 — Stewardship Pass (Hygiene · Coherence · Depth)

Sixteen-item stewardship pass across four tiers, executed by a team of nine
specialised sub-agents working in tandem. Removes decay, tightens IndieWeb
posture, and adds the next-best refinements that deepen the Data Druid
aesthetic. Plan archived at `/root/.claude/plans/review-the-site-build-greedy-willow.md`.

### Removed (Hygiene)
- **Pre-Eleventy artifacts** — Deleted root `index.html`, `posts.html`, `now.html`, `colophon.html`, `404.html`, and the root `assets/` directory (`site.css`, `theme-toggle.js`, `seb-stamp.jpeg`, `favicon.svg`). The Eleventy build under `src/` has been the source of truth since 2026-03-10; only `src/assets/*`, `CNAME`, and `.nojekyll` are passthrough-copied to the deploy artifact, so deletion has no effect on the deployed site.
- **Stale planning docs** — Moved `IMPLEMENTATION_PLAN.md`, `HANDOFF.md`, `PHASE1_AUDIT.md`, `docs/IMPROVEMENT_AUDIT.md`, `docs/IMPROVEMENT_PLAN.md`, `docs/VALIDATION_REPORT.md` to `docs/archive/`, each prepended with an "ARCHIVED" header so git history is preserved without polluting current signal. README "Project Structure" section updated.

### Fixed (Hygiene)
- **Moss divider didn't theme** — `dividers/moss-divider.svg` hardcoded hex colors and was rendered via `background-image` on `<hr>`; neither path respected the active theme. Replaced with `mask-image` driven by `background-color: var(--accent)`, so the divider sage tracks light/dark tokens. SVG fills converted to `currentColor`.
- **`scroll-behavior: smooth` always-on** — Wrapped in `@media (prefers-reduced-motion: no-preference)` so users with reduced-motion preferences get instant in-page anchor jumps (WCAG 2.3.3).
- **Writing-index duplication risk** — `writing.njk` rendered `collections.writing` and `gardenPosts` as separate sections with no de-dup. A future native post setting `syndicated: true` + `gardenUrl` would have appeared twice. Now skips garden posts whose `url` matches a syndicated native post's `gardenUrl`.

### Changed (Hygiene)
- **Honest sparse resume content** — Replaced `_data/resume.yml` scaffold ("Job Title — Organization Name", "Previous Role") with real-but-minimal content: name, tagline, contact, profiles, and a `currently:` paragraph. `experience`/`education`/`skills`/`projects` keys removed entirely; `resume.njk` now guards each section behind `{% if %}` so the route renders cleanly with sparse data and re-renders the full template the moment those keys are populated.
- **Resume "Download PDF" button class** — Was reusing `class="theme-toggle no-print"` for an unrelated control. Renamed to `button button--print no-print` with a minimal `.button` rule in `components.css`. Theme-toggle class now exclusively identifies the actual theme toggle.
- **`/now/` datestamped** — Added `updated:` frontmatter field and a small `<time class="dt-updated">` line below the heading rendering "Updated *date* · *daysAgo*". The Now page is the canonical "is this still tended" page; the contract is now visible.
- **`/uses/` and `/links/` cleaned** — Removed "*To be filled in.*" placeholder sections.

### Added (Coherence — meta + structure)
- **`<meta name="theme-color">`** — Two media-scoped tags in `base.njk`: parchment `#f5f2eb` for light, forest-night `#0f1a14` for dark. Mobile address-bar tints harmonize with the palette.
- **OpenGraph + Twitter card** — Full set in `base.njk`: `og:title`, `og:description`, `og:url`, `og:type` (article for `/writing/<slug>/`, website elsewhere), `og:image`, `og:site_name`, plus Twitter equivalents. New 1200×630 monogram-on-parchment OG image at `src/assets/img/og.png` (with `og.svg` source). Honors the IndieWeb principle of publishing visible data for humans first, machines second.
- **`/sitemap.xml`** — `src/sitemap.njk` (Nunjucks template iterating `collections.all`) writes `<urlset>` with `loc` + `lastmod`. `<link rel="sitemap">` discovery in `base.njk`.
- **`post.njk` h-entry layout** — Native single-post pages (`/writing/<slug>/`) used `layout: base.njk` directly and contained no `h-entry` wrapper, so webmentions targeting those URLs hit a page without machine-readable post metadata. New layout exposes `p-name`, `dt-published`, `dt-updated`, `e-content`, `p-author` (nested h-card), `u-url` permalink, `p-category` for tags, and `u-syndication` for posts that opt in via `syndicated: true` + `gardenUrl`. `hello-indieweb.md` switched to `layout: post.njk`. Minimal post-page styling appended to `components.css`.

### Added (Depth — IndieWeb upgrades)
- **Tag archives** — `tagList` collection in `eleventy.config.js`, paginated `src/writing/tags.njk` producing `/writing/tags/<tag>/` for each unique tag in the writing collection. "Browse by tag" line on `/writing/` linking to each archive.
- **Discoverable keyboard shortcuts** — Quiet "Press <kbd>?</kbd> for shortcuts · Keyboard reference" hint in the footer (uses `--muted`, `--text-xs`). New `/keyboard/` page documents the chord set so users without JS can still discover the navigation. Linked from `/colophon/`.
- **Per-page "last updated"** — `gitLastModified` Eleventy filter runs `git log -1 --format=%cI` against `page.inputPath`. `footer.njk` renders `<time class="dt-updated">Last updated *date*</time>` when the filter resolves. Falls back gracefully (renders nothing) when git is unavailable, e.g. shallow CI clones. Reinforces the site's "workspace, not showroom" framing.
- **Received webmentions on native posts (interactions only)** — New `scripts/webmentions.js` (graceful-degrade fetch from webmention.io filtered to `in-reply-to` / `like-of` / `repost-of` / `bookmark-of`, grouped by target URL, sorted desc). Wired into `npm run build` alongside garden-sync. `post.njk` renders an `h-cite` list inside a `.webmentions <section>` when the current page has cached mentions, plus a "Send a webmention" prompt link near the post footer. Initial cache `_data/webmentions.json` committed for graceful-degrade on CI fetch failure.

### Architecture notes
- All build-script regenerated data files (`_data/gardenPosts.json`, `_data/webmentions.json`) are committed and survive transient fetch failures via the same graceful-degrade pattern.
- 16 in-scope items shipped (Tier 1–3 of plan); Tier 4 stretch items (Bluesky automation, IndieAuth, font subsetting, image WebP) remain in `BACKLOG.md` as Ideas.

---

## 2026-03-11 — Testing & QA Pass

Comprehensive testing phase covering all 11 pages, responsive design, accessibility, microformats, and CI/CD.

### Fixed
- **Mobile navigation overlap** — Header nav items and site mark collided at 375px. Added `flex-wrap` media query at `max-width: 600px` in `components.css`.
- **Wikilink artifacts in garden excerpts** — `[[Data Fluency]]` wikilink syntax from Obsidian appeared raw in the "Beyond the binary" post excerpt. Added `stripObsidian()` function to `garden-rss.js` that strips `[[...]]` markup from all excerpts.
- **CI build missing garden sync** — `build-deploy.yml` ran `npx @11ty/eleventy` directly, skipping the garden sync pre-build step. Changed to `npm run build` which includes `node scripts/garden-rss.js &&` prefix.

### Verified
- All 11 pages render correctly (Home, Projects, Writing, Resume, Now, Colophon, Uses, Links, 404, hello-indieweb post, feed.xml)
- Theme toggle cycles Light → Dark → System with localStorage persistence
- Self-hosted fonts load from `/assets/fonts/` — zero Google Fonts requests
- PNG + SVG favicons both present in HTML head
- Atom feed valid with correct metadata and hello-indieweb entry
- Garden sync produces 9 posts with clean data (no wikilinks, valid status values)
- IndieWeb microformats: h-card (homepage), h-feed + h-entry (writing), h-resume (resume), rel="me", u-syndication
- Accessibility: `lang="en"`, skip link → `#content` on `<main>`, `aria-current="page"`, focus-visible outlines
- Webmention endpoints present in `<head>`
- Responsive: no horizontal overflow at mobile (375px), tablet (768px), desktop (1280px)
- Print CSS: nav/footer hidden, black-on-white, page-break-inside:avoid on resume entries

---

## 2026-03-11 — Backlog Complete

All 22 Linear issues (COG-250–271) now done. Zero remaining items from the redesign sprint.

### Added
- **Self-hosted IBM Plex Mono** — 4 WOFF2 files (Regular, Italic, SemiBold, Bold) in `src/assets/fonts/`, `@font-face` declarations in `tokens.css`. Google Fonts CDN import removed. (COG-268)
- **Favicon PNG fallback** — 32x32 PNG generated from SVG via rsvg-convert, added to `base.njk` alongside SVG favicon. (COG-269)
- **Garden RSS generator** (`scripts/garden-rss.js`) — Standalone Node script that fetches the Obsidian Publish cache manifest from cognitivearchitecture.ca, extracts published essays/frameworks/long-form content, and outputs `_data/gardenPosts.json` with title, URL, date, excerpt, status, and tags. (COG-270)
- **Garden → Eleventy pipeline** — Writing page now shows a "From the Garden" section with 9 automatically syndicated posts from cognitivearchitecture.ca, each with status badges and "Read in the garden" links. `npm run build` runs garden-sync as a pre-build step. (COG-267)
- **`garden-sync` npm script** — `node scripts/garden-rss.js` available as standalone command.

### Changed
- **Build command** — `npm run build` now runs `garden-sync` before Eleventy build.
- **Writing page** — Split into "Posts" (manual/native) and "From the Garden" (automated) sections.

---

## 2026-03-10 — Eleventy Build Complete

Full site rebuilt from 4 hand-written HTML pages into an Eleventy-powered personal site with the Data Druid aesthetic. All 15 deliverables from HANDOFF.md completed.

### Added — Foundation
- **Eleventy 3.x scaffold** — `package.json`, `eleventy.config.js`, YAML data extension, RSS plugin, passthrough copy (COG-250)
- **CSS architecture** — 5-file system: `tokens.css`, `base.css`, `components.css`, `utilities.css`, `print.css` (COG-251, COG-265)
- **Data files** — `site.json`, `navigation.json`, `projects.json`, `profiles.json`, `resume.yml` (COG-266)

### Added — Layouts & Templates
- **Base layout** (`base.njk`) — HTML shell with `<head>` (meta, fonts, CSS, webmention/IndieWeb links), skip link, nav, footer (COG-252)
- **Navigation** (`nav.njk`) — Data-driven from `navigation.json` with `aria-current="page"`, pixel monogram site mark
- **Footer** (`footer.njk`) — Secondary nav links from `navigation.json`
- **Partials** — `project-card.njk`, `post-card.njk`, `garden-section.njk`

### Added — Pages
- **Home** (`index.njk`) — Hero with portrait, Garden section, featured project card, latest writing, profile links, h-card microformat (COG-253)
- **Projects** (`projects.njk`) — CivCitDev overview + project cards from data with status badges (COG-254)
- **Writing** (`writing.njk`) — POSSE hub with h-feed wrapper, post cards, Atom feed at `/feed.xml` (COG-255)
- **Resume** (`resume.njk`) — Data-driven from `resume.yml`, h-resume microformat, print stylesheet, "Download PDF" button (COG-256)
- **Content pages** — Now, Colophon, Uses, Links migrated/created as Markdown with base layout (COG-257)
- **404** — Custom styled error page (COG-262)

### Added — Visual Identity
- **Pixel art SVGs** — Monogram (`monogram.svg`), moss divider (`moss-divider.svg`), forest-floor texture (`forest-floor.svg`) (COG-258)
- **Theme toggle** (`theme-toggle.js`) — System/Dark/Light cycle, localStorage persistence, progressive enhancement (COG-259)
- **Dark mode** — "Forest at night" aesthetic with deep greens and warm shadows, distinct from light mode (COG-260)

### Added — Infrastructure
- **GitHub Actions** (`build-deploy.yml`) — Node 22, `npm ci`, Eleventy build, deploy to GitHub Pages (COG-263)
- **Accessibility** — Skip links on all pages, WCAG AA contrast (fg/bg 14.06:1, link/bg 8.21:1, muted/bg 4.79:1), alt text on all images, `aria-current` nav (COG-261)

### Changed
- **Webmention workflow** — Updated source URL from `/posts.html` to `/writing/` (COG-264)
- **Typography** — Fixed h2 size from 1.1rem to 1.5rem; IBM Plex Mono for headings + code via Google Fonts
- **Assets relocated** — `seb-stamp.jpeg` and `favicon.svg` moved to `src/assets/img/`
- Eleventy config uses `eleventy.config.js` (ESM) with `"type": "module"` in package.json

### Not Yet Built
- COG-267: Garden RSS → Eleventy data pipeline (POSSE automation)
- COG-268: Self-host IBM Plex Mono (WOFF2) — currently Google Fonts CDN
- COG-269: Favicon PNG fallback
- COG-270: Garden RSS generator for Obsidian Publish

---

## 2026-03-09 — Design Sprint

### Added
- **DESIGN_BRIEF.md** — Approved design specification for full site redesign. Documents the Data Druid aesthetic (Caves of Qud meets iOS), color palette, typography (IBM Plex Mono headings, system stack body), pixel art visual layer, and page map.
- **HANDOFF.md** — Implementation brief for Claude Code with target Eleventy architecture, POSSE pipeline spec, page specifications, build priority order, and definition of done for all 15 deliverables.
- **POSSE_POST_TEMPLATE.md** — Reference front matter structure for syndicated writing posts.
- **RESUME_TEMPLATE.yml** — YAML scaffold defining the data shape for the resume page.
- 22 Linear issues (COG-250 through COG-271) covering the full build from scaffold to deployment, including Garden RSS generator (COG-270) and documentation updates (COG-271).

### Changed
- **BACKLOG.md** — Promoted all sprint items to In Progress (tracked in Linear). Archived Ideas now covered by the Design Brief. Retained only genuinely deferred items (IndieAuth, Micropub, Bluesky automation, cron rebuilds).
- **README.md** — Rewritten to reflect the Eleventy stack, new project structure, build commands, and design direction. Removed "no build tooling" non-goal.

### Decisions Resolved
- **Stack:** Eleventy 3.x + Nunjucks + vanilla CSS + GitHub Actions → GitHub Pages.
- **Aesthetic:** Data Druid — forest palette, pixel-art accents, IBM Plex Mono, "forest at night" dark mode.
- **Typography:** IBM Plex Mono (headings + code), system font stack (body).
- **Writing/POSSE:** Posts originate in the garden (cognitivearchitecture.ca), syndicated as excerpts. Automated RSS pull at build time; manual markdown fallback retained.
- **Resume:** Data-driven from YAML, rendered by Eleventy template, print stylesheet for PDF output.
- **Pixel art:** AI-generated during the build session — icons, dividers, monogram, textures.

---

## 2026-01-13

### Added
- Deployed `sebthecanadian.ca` via GitHub Pages (branch: `main`, folder: `/ (root)`).
- Configured custom domain: `www.sebthecanadian.ca`.
- Added `now.html` and `colophon.html`.
- Added primary navigation (`<header><nav>...</nav></header>`) across pages with `aria-current="page"` on the active page.
- Added a semantic "last updated" footer using `<time datetime="YYYY-MM-DD">`.
- Added an accessibility skip link (`Skip to content`) targeting `id="content"` on `now.html`.
- Added site stylesheet at `assets/site.css`.
- Linked stylesheet from pages via `<link rel="stylesheet" href="/assets/site.css" />`.

### Changed
- Updated `index.html` to include:
  - canonical URL (`<link rel="canonical" href="https://www.sebthecanadian.ca/" />`)
  - basic IndieWeb conventions (`h-card`, `p-name`, `p-note`, `rel="me"`)
  - consistent semantic structure (`header`, `main`, `footer`).
- Updated `now.html` to include:
  - shared navigation + semantic structure
  - skip link + `id="content"` main landmark.
- Updated `colophon.html` to include shared navigation and remove redundant internal "Home" link in the page header.

### Security
- HTTPS enforced for `www.sebthecanadian.ca` (GitHub Pages TLS issuance completed; "Enforce HTTPS" enabled).

### Infrastructure / Ops Notes
- Cloudflare DNS configured for GitHub Pages:
  - `www` as CNAME to `seb-the-canadian.github.io` (DNS only).
  - Apex `@` A records to GitHub Pages IPs (DNS only).
- Confirmed GitHub Pages build + deployment workflow runs succeed.
