# Notes for AI assistants

This repo publishes essays to dfbr.co.uk (Jekyll site in `docs/`).

## Adding or changing an essay

Follow [BUILDING_EPUBS.md](BUILDING_EPUBS.md). In short:

1. Essay in `docs/_posts/YYYY-MM-DD-<slug>.md`; its images (and cover, if you
   make one) in `docs/assets/essays/<slug>/`.
2. Push to `main`. The **Build EPUB** Action builds the EPUB, converts it
   into the other enabled formats (AZW3, MOBI), fills in the front matter
   (`epub_download`, `layout`, `word_count`...), makes a cover if there is
   none, commits it all back to `main` and redeploys the site.
3. Pull before editing the essay again.

To build locally, use `./build_epub.sh docs/_posts/YYYY-MM-DD-<slug>.md`,
which runs the same builder as the Action.

Rules:

- EPUBs are built only by `.github/scripts/build_epub.py` (directly, via
  `build_epub.sh`, or via the Action). It always uses the house stylesheet
  `docs/_posts/epub.css`. Never let an EPUB set a background colour behind
  the text.
- Don't hand-edit EPUB files or call pandoc yourself. Fix the source, the
  stylesheet or the builder, then rebuild.
- Images must be public domain or suitably licensed, with credits.

## Ebook formats

`docs/_data/ebook_formats.yml` is the single switch for which formats exist.
The builder builds every enabled format and the site
(`docs/_includes/downloads.html`, used by `essay.html` and `index.html`)
shows a download link for each enabled format whose file exists.

- The EPUB is always built and checked first; AZW3 and MOBI are converted
  from it with Calibre's `ebook-convert`. If `epub` is disabled it is still
  built, just not published.
- Every format lives at the post's `epub_download` path with the extension
  swapped (`<slug>.epub`, `<slug>.azw3`, `<slug>.mobi`). There are no
  per-format front matter fields; don't add any.
- To add, drop or reorder a format, edit only the YAML. Don't hard-code
  format names or download links in layouts or posts.
- Disabling a format hides its links but doesn't delete files.
- `--formats-only` (or the Action's `formats-only` mode) converts existing
  EPUBs into the enabled formats without rebuilding them; pushing a change to
  the YAML does this for every essay.
- Kindle formats must keep `--share-not-sync` in their `convert_options`.
  It marks the book as a personal document; without it (cdetype EBOK)
  Kindles show a blank cover for downloaded or sideloaded books. The builder
  refuses a MOBI/AZW3 that is marked EBOK or has no cover.
- The site's download buttons are styled in `docs/assets/css/site.css`
  (`.actions`, `.read-online`, `.downloads`, `.chip`). Space them with
  margins, not flex/grid `gap`, which old browsers (the Kindle's) ignore.
- Emailing to a Kindle (Send to Kindle) uses the EPUB; Amazon no longer
  accepts MOBI by email.
