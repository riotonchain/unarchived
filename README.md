# unarchived

leftist reading in indonesian, open for everyone. an editorial front
page — one big lead, a few picks, then the shelf: 1,340 titles from
six open archives. search, read, or open at the source. no login, no
paywall.

all resources are free — no paywalls, no masters.

v0.3.0: editorial redesign. masthead with dateline, featured lead with
a standfirst pulled from the text, secondary picks, then the shelf.
white base with yellow only as a small accent.

## sources

1. pustaka anarkis — https://pustaka.anarkis.org/
2. sea anarchist library — https://sea.theanarchistlibrary.org/category/language/bahasa-indonesia
3. pustaka taratsa — https://pustaka.taratsa.id/
4. perpustakaan anarkis — https://id.anarchistlibraries.net/
5. marxists internet archive — https://www.marxists.org/indonesia/
6. masasilam — https://masasilam.com/

1,340 titles, no duplicates. 1,099 can be read right here on the site
(local text). the rest link out to their source — see UNOPENABLE.md for
the full list of titles that can't be read directly on the site.

## deploy to github pages

1. push this folder to the `main` branch of a public repo.
2. repo settings → pages → source: deploy from a branch → branch `main`,
   folder `/ (root)`.
3. the site goes live at `https://<username>.github.io/unarchived/`.

static site, no backend. bookmarks, reading progress, theme and
highlights live in each browser's localstorage.

## structure

- `index.html` — the whole site, one file (catalog data embedded).
- `assets/teks/*.json` — local texts, one file per readable title
  (index = position in the catalog).
- `UNOPENABLE.md` — every title that can't be read directly on the site,
  with the reason, plus a verdict per source.
