# Updating the words on the site

A step-by-step guide to changing the text on sebthecanadian.ca by hand:
where each piece of copy lives, how to edit it, how to preview it on your
Mac, how to publish it, and how to confirm it went live. It assumes no
system-administration background. The brand rules (colour, type, voice)
are in [`brand.md`](brand.md); this guide is about the words.

Every command below goes in its own block. Copy it, paste it into
Terminal, press Return.

## The short version

1. Find the file that holds the text (table below).
2. Edit it in any text editor and save.
3. Preview on your Mac with `npm run dev`.
4. Commit and push with git.
5. Wait one to three minutes, then check the live page.

## What you need, once

- **The site's folder on your Mac.** If you don't have one yet, clone it:

```bash
git clone https://github.com/Seb-the-Canadian/sebthecanadian.ca.git
```

- **Node.js** (version 22 or newer). Check with:

```bash
node --version
```

  If that prints "command not found", install Node from <https://nodejs.org>
  (the LTS download) and open a new Terminal window.

- **The site's dependencies**, installed inside the folder. Do this the
  first time, and again whenever `package.json` changes:

```bash
npm install
```

All later commands assume Terminal is inside the site's folder. Get there
with `cd` followed by the folder's path, for example:

```bash
cd ~/sebthecanadian.ca
```

## Where each piece of text lives

Paths are relative to the site's folder. "Front matter" is the block
between the two `---` lines at the top of a page file; it holds the page
title and description and is best left alone unless you mean to change
those.

| Page | What you see | File | Notes |
|------|--------------|------|-------|
| Every page | The site name in the browser tab, the fallback description, the author name | `_data/site.json` | JSON: keep the quotes and commas |
| Every page | The top nav (Home, Projects, About) | `_data/navigation.json`, the `primary` list | Order of the list is the order on screen |
| Every page | The footer links (Résumé, Uses, Links, Colophon, Email, RSS) | `_data/navigation.json`, the `colophon` list | `"external": true` marks links that leave the site |
| Every page | The footer small print: the keyboard-hint line and the © line | `src/_includes/footer.njk` | HTML; change only the words |
| Home | Your name, the one-line statement under it, the identity tags (data governance · information architecture · civic tech · data sovereignty · self-hosting · Toronto/ON) | `src/index.njk`, the `home-hero` block near the top; the tags are the hero meta spans | HTML |
| Home | The paragraph under the rule (the lede) | `src/index.njk`, the `home-lede` paragraph | HTML; `&mdash;` is a dash |
| Home | The open-to line, in mono under the lede: one sentence on what you are open to, ending with the email as a link, in your voice. One way I've done this: `I'm open to … <a href="mailto:hello@cognitivearchitecture.ca">hello@cognitivearchitecture.ca</a>` | `_data/site.json`, the `openTo` key | HTML allowed; an empty value (`""`) renders nothing, so the line is absent until you write it |
| Writing | The garden slot in the Writing room: whether it shows, its label, its sentence and its link. One way I've done this: flip `show` to `true` once the garden question is decided | `_data/writing.json`, the `elsewhere` object (`show`, `label`, `text`, `url`) | `show: false` hides the row; the other three fields wait unchanged |
| Home | Section labels (Work, Writing, Now, Write) | `src/index.njk`, the `<h2 class="eyebrow">` lines | |
| Home, Projects | The project rows (name, one-line description, status) | `_data/projects.json` | One object per project; case studies are added through `portfolio-clearance.md`, not here |
| Home | The Now block | `_data/now.json` | Two fields: `currently` (the prose, HTML links allowed) and `updated` (the date, `YYYY-MM-DD`). The "tended / resting / fallow" state comes from the date, so update the date when you update the text |
| Home | The Write block's links (Bluesky, GitHub, ORCID, LinkedIn, on the `contact/` row) | `_data/profiles.json` | These also become the `rel="me"` identity links in the page head and the profile list in the structured data. `_data/resume.yml` keeps its own copy of the four, so change both |
| Every page | The picture shown when a link is pasted into LinkedIn or Bluesky (the share card), and its one-sentence description | `scripts/generate-og.py` draws the cards; the description of each is the `ogCardAlts` lookup in `src/_includes/base.njk` | Change both together; each card must stay 1200 × 630 pixels |
| About | Everything on the page | `src/about.md` | Markdown; the opening paragraph is HTML inside `<p class="lede">`. The build section lives on the colophon; the page shows no build date |
| Résumé | Everything: name, tagline, summary, experience, credentials, profile links | `_data/resume.yml` | YAML: indentation matters; multi-paragraph fields are split on blank lines. Keep the `|` after a field name when the text runs over several lines |
| Résumé | The photo | `src/assets/img/seb-headshot.jpg` and `seb-headshot.webp` | 1086 × 724 pixels (the two shots side by side are on purpose). Browsers load the WebP; the JPG is the fallback, so replace the JPG and then make the WebP again from it. One way I've done this, from the repository folder: `python3 -c "from PIL import Image; im=Image.open('src/assets/img/seb-headshot.jpg'); im.save('src/assets/img/seb-headshot.webp', 'WEBP', quality=80, method=6, icc_profile=im.info.get('icc_profile'))"` (quality 80). The command does not resize, so export the JPG at 1086 pixels wide first and the WebP comes out the same width. If you replace it with another size, change the `width` and `height` on the `<img>` in `src/resume.njk` to match |
| About | The pixel portrait | `src/assets/img/seb-pixel-portrait-340.webp` and `-510.webp` | Two sizes of the same picture, twice and three times the 170-pixel circle it is shown in, so it stays sharp on sharper screens. The source art (`seb-pixel-portrait.jpg`, 886 × 886) now lives only in the git history. One way I've done this: shrink it evenly, so no pixel gets blended with its neighbours, with `im.resize((340, 340), Image.BOX)` and `(510, 510)` in Pillow, then save each as WebP at quality 80 like the photo |
| Projects | The intro paragraph | `src/projects.njk`, inside `{% set mastheadLede %} … {% endset %}` | |
| Uses | Everything | `src/uses.md` | Markdown; the intro is in the `mastheadLede` block |
| Links | Everything | `src/links.md` | Markdown; same shape as Uses |
| Keyboard reference | Everything | `src/keyboard.md` | The chord table must match `src/assets/js/keyboard-nav.js`: add or remove chords in both |
| 404 page | The text | `src/404.md` | |
| 404 page | The cliff picture | `src/assets/img/pixel/404.webp` | For now a quality-80 WebP of the earlier `404.png` (in the git history), with its own 400 × 400 as width and height (the page shows it 320 pixels wide); it is waiting for a redraw with each drawn square at its true size and the background left see-through instead of painted |
| Writing | The page intro and the stage key; the posts | `src/writing.njk`; `src/writing/*.md` | New notes usually arrive from Drafts: see "Publishing a note" |
| For machines | The crawler note and the hidden "for curious humans" file | `src/llms.txt`, `src/stranger.txt` | Plain text |

Things that look like text but are generated: the footer's "Last updated"
(from git), "last built" (from the build), the season word in the page
source, the sitemap and the feed.

### A few editing rules

- **Markdown** (`.md` files): `**bold**`, `*italic*`, `[link text](https://…)`.
  Blank lines separate paragraphs.
- **JSON** (`.json` files): every value in double quotes, a comma after
  every item except the last, no comments. A missing comma breaks the
  build, and the build log will say where.
- **YAML** (`resume.yml`): indentation with spaces, never tabs. Quote any
  value that contains a colon.
- **HTML entities** you'll see in the files: `&mdash;` is an em dash,
  `&rarr;` an arrow, `&middot;` a middle dot, `&nbsp;` a space that
  won't break. Leave them; they are the house style.
- If you change a brand rule rather than a sentence (a colour, a font, how
  the theme switch behaves), that is a `brand.md` change too; see its
  pre-ship list.

## Preview on your Mac

Start the preview server from the site's folder:

```bash
npm run dev
```

Open <http://localhost:8080/> in a browser. Every time you save a file the
page rebuilds and reloads. When you're done, go back to Terminal and press
Control+C to stop it.

What to check before publishing: the page in light and dark (the switch
in the header), and at phone width (in Safari, Develop → Enter Responsive
Design Mode; if there is no Develop menu, turn it on in Safari → Settings
→ Advanced).

A note on the keyboard in Safari: by default Safari's Tab key only visits
text fields, so on most sites Tab seems to do nothing. This site puts its
links and buttons into Safari's Tab order itself, so plain Tab works here.
Elsewhere, hold Option while pressing Tab, or turn on Safari → Settings →
Advanced → "Press Tab to highlight each item on a web page".

Before you publish, run the full build once. It is the same command
GitHub runs, so if it passes here it will pass there:

```bash
npm run build
```

It fetches the latest garden posts and webmentions, checks the case
studies, writes the site into `_site/`, and then checks that the
content-security policy still lists every small script written into the
pages (`scripts/csp-check.js`; if it fails, it prints the hash to put into
`src/_includes/base.njk`). A line starting with `Error`
means something to fix, usually a comma or a quote in a JSON or YAML file;
the message names the file. A `warning` about the garden fetch is not a
problem: the build keeps the last good copy.

## Publish

Get any changes that landed on GitHub since you last looked:

```bash
git pull
```

See which files you changed:

```bash
git status
```

See the exact lines (press `q` to leave the view):

```bash
git diff
```

Stage everything you changed:

```bash
git add -A
```

Commit with a short message that says what changed, in plain words:

```bash
git commit -m "Update the Now block for November"
```

Push it to GitHub, which publishes it:

```bash
git push
```

Two conventions to keep: a user-visible change gets a line in
`CHANGELOG.md` under a dated heading (look at the top of the file for the
shape), and the repo is public, so read your change once for anything
that shouldn't be.

If you would rather not use Terminal for a one-line fix, GitHub's web
editor works too: open the file on github.com, click the pencil, edit,
and "Commit changes". That commits straight to `main` and publishes just
the same.

## What happens after you push

Pushing to `main` starts the "Build and Deploy" workflow in GitHub
Actions. It installs dependencies, runs `npm run build`, and hands
`_site/` to GitHub Pages. The whole thing usually takes one to three
minutes.

Watch it at <https://github.com/Seb-the-Canadian/sebthecanadian.ca/actions>:
a yellow dot is running, a green tick is done, a red cross failed. Click a
run to read its log.

The same workflow also runs by itself every day at 09:17 UTC (05:17 in
Toronto during daylight time, 04:17 in winter), which is how garden posts
and webmentions refresh without a commit, and you can start it by hand
from the Actions page with "Run workflow".

## Check it went live

Open the page you changed on <https://sebthecanadian.ca>. If you still
see the old text, the browser is showing its own saved copy: reload with
Shift held, or open the page in a private window. The footer's "last
built" time tells you whether you are looking at the new build.

The pages are served by Cloudflare, and every build replaces the old
files there, so there is nothing to clear or purge by hand.

If nothing has changed after five minutes:

1. Open the Actions page. A red cross on the latest run means the build
   failed; click it, then the "build" job, and read the last lines of the
   log. The usual cause is a typo in a JSON or YAML file.
2. Fix the file, commit and push again. The next run replaces the failed
   one.

## Undo a change

See the last few commits:

```bash
git log --oneline -5
```

Make a new commit that reverses one of them (paste its code in place of
`abc1234`), then push:

```bash
git revert abc1234
```

```bash
git push
```

Never rewrite history on `main`; a revert is a new commit and keeps the
record straight.

## Publishing a note

Notes go from Drafts straight to the site; no Terminal needed.

1. In Drafts, run **New Draft with Template** and pick **Note**. Type the
   title over `<|Title>` and the note over `<|Note>`.
2. Leave a blank line between paragraphs. A single line break joins the
   two lines into one paragraph.
3. Run **Publish Note → sebthecanadian.ca** (in the PROMOTE group) and
   confirm. It commits `src/writing/<slug>.md` to `main`, and the note is
   live at `/writing/<slug>/` one to three minutes later.
4. To change a published note, edit the same draft and run the action
   again: it updates that note rather than making a new one.

The action refuses a draft without a title and body, or with a template
placeholder still in it, and warns before sending anything that mentions
your employer. Each note's front matter carries `type: note` and
`stage: seedling`; move a note on by editing `stage` to `budding` or
`evergreen` in its file.

If the action says GitHub refused it, the token has probably expired
(28 Oct 2027): make a new fine-grained token for this repository with
Contents: Read and write, then in Drafts open Settings → Credentials,
forget "GitHub · sebthecanadian.ca", and run the action again. It asks
for the token and for the words to warn on (an employer name, say) again;
those words stay in Drafts, never in this repository. The script itself,
and how to reinstall it, is in `tools/drafts/`.

## Changing a post that has figures

Two posts are written by hand rather than from Drafts, because Drafts
can't carry figures: "Down and Out, revisited" and "Reading power, sphere
by sphere". Don't run **Publish Note** for these; edit the file instead.

| Post | Words and figures | Figure styles |
|------|-------------------|---------------|
| Down and Out, revisited | `src/writing/revisiting-down-and-out.md` | `src/assets/css/posts/revisiting-down-and-out.css` |
| Reading power, sphere by sphere | `src/writing/reading-power-sphere-by-sphere.md` | `src/assets/css/figures.css` and `src/assets/css/posts/spheres-ledger.css` |

- **The words** between the figures are ordinary Markdown.
- **The figures** are the blocks that start with `<figure` or
  `<div class="fig-seq`. You can change the words inside them; leave the
  tags, the `class="…"` and `id="…"` parts, and the numbers in the
  drawings alone. Meaning in a figure rides on marks, not colour
  (`docs/pen-and-pixel.md`).
- **Each time you change one of these posts,** set `updated:` in its front
  matter to today's date (`YYYY-MM-DD`) and add a dated line at the bottom
  of `## Revisions`, in the same shape as the ones there:
  `- **4 Dec 2026.** What changed, in a sentence.`
- **That line makes a new version.** Once a post has two or more, it shows
  a "How this page has grown" figure, and each version gets its own page
  (`/writing/<slug>/v1/`, `/v2/` …), built from the site's history with the
  changes since the version before marked. Commit the line together with
  the change it describes, in one commit; content committed before its
  line ends up in the version before. Typo fixes
  need no line: they become part of the newest version, so a fix to a
  passage an older version already had shows there as "changed".
  Two revisions in one pull request are fine with **Merge pull request**
  (a merge commit). With **Squash and merge** the one between is lost: the
  build leaves that version out and warns.
- **When it stops changing,** delete the `inProgress: true` line (the "in
  progress" tag goes, and the post moves out of `evolving/`) and move
  `stage` on to `budding` or `evergreen`.

Preview it the usual way (`npm run dev`), in light and dark and at phone
width, then publish as above.

## Publishing work that's on a branch

Sometimes a change is built on a branch in a separate folder, so `main`
stays untouched until you've read it. "Reading power, sphere by sphere"
was built that way: branch `writing/spheres-ledger`, in the folder
`~/sebthecanadian.ca-spheres`. To publish it, send the branch to GitHub
and merge it there.

Go to the branch's folder:

```bash
cd ~/sebthecanadian.ca-spheres
```

Check there is nothing left uncommitted (it should print nothing):

```bash
git status --short
```

Send the branch to GitHub:

```bash
git push -u origin writing/spheres-ledger
```

On github.com, open the repository. A yellow bar offers **Compare & pull
request**; click it, read the changes in **Files changed**, then click
**Merge pull request** and **Confirm merge**. Merging puts it on `main`,
and `main` is what goes live, one to three minutes later. Check it the
same way as any change (see "Check it went live").

To take it back down after merging, open the merged pull request and
click **Revert**, then merge the pull request that makes. That is a new
commit, so `main`'s history stays straight.

Once it's merged, tidy away the separate folder. Go to the main folder:

```bash
cd ~/sebthecanadian.ca
```

Remove the branch's folder (the branch itself stays on GitHub):

```bash
git worktree remove ../sebthecanadian.ca-spheres
```
