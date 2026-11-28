# Deployment

This repo deploys its showcase site (`index.html`) to GitHub Pages
straight from the `main` branch. No build step is needed — the site is
plain HTML + CSS, and Pages is already set to deploy from the branch.

## How to deploy

1. Upload all files in this folder to the `lunagta-menu/lunagta-menu.github.io` repo (root of
   the repo). The repo starts with only a default README.md — the upload
   will replace it with the Luna README.
2. That is it. GitHub Pages serves the `main` branch, so the new
   `index.html` goes live automatically a minute or two after upload.
3. Your site is live at `https://lunagta-menu.github.io/`.

> The file `.github/workflows/deploy.yml` is **not** uploaded. It is the
> GitHub Actions deploy workflow, kept here only if the repo is ever
> switched to Actions deployment (Settings → Pages → Source → GitHub
> Actions). Right now the repo deploys from the branch, which already
> works — do not change the Pages source.

## Upload it like a professional developer

Do **not** upload everything in one giant "Add files via upload"
commit. Upload in small, separate commits with clear messages, in this
order:

1. `Add Luna Mod Menu guide and README` — `README.md`
2. `Add install, FAQ, features and troubleshooting docs` — `docs/`
3. `Add community files` — `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`,
   `SECURITY.md`, `CHANGELOG.md`
4. `Add GitHub Pages showcase site` — `index.html`
5. `Add site images and favicon` — `public/`
6. `Add site stylesheet` — `styles/globals.css`
7. `Add SEO files` — `sitemap.xml`, `robots.txt`
8. `Add bug report template` — `.github/ISSUE_TEMPLATE/bug_report.md`
9. `Add pull request template` — `.github/PULL_REQUEST_TEMPLATE.md`
10. `Add deployment notes and gitignore` — `DEPLOYMENT.md`, `.gitignore`

One logical change per commit, with a message that says what it does.
That is how a real developer's history looks — and it is also easier to
undo one step if something goes wrong.

## Files that make up the site

- `index.html` — the showcase landing page.
- `styles/globals.css` — the source stylesheet for the site
  (`index.html` is the exported, self-contained build).
- `public/` — images used by the site (hero image, favicon).
- `README.md` — the repo front page and download guide.
- `sitemap.xml`, `robots.txt` — SEO files so Google can find and index
  the Pages site.

## Google indexing

- After the site is live, submit `https://lunagta-menu.github.io/`
  in Google Search Console (URL Inspection → Request Indexing) and add
  the sitemap URL `https://lunagta-menu.github.io/sitemap.xml`.
- Indexing still takes days to weeks — a sitemap helps Google find the
  page, it does not force instant ranking.
- Ranking comes from the README (the repo page Google actually ranks)
  plus backlinks — not from the Pages site alone.

## Long-term stability

- This repo is guide-only: no `.dll`, `.asi` or `.exe` files are
  uploaded. Never upload the actual menu files — that is what gets
  repos removed.
- No fake numbers: no invented download counts, ratings or versions.
  The README says plainly that Luna is discontinued and may not work
  on the latest patches.
- The repo is a dedicated `.github.io` site repo, separate from the
  original Luna repo — the guide and the site live together here.
