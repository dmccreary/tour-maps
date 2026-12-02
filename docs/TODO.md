# Zensical Migration TODO

Flagged during the MkDocs → Zensical migration (2026-12-01). Not fixed here
per the "never fabricate content" rule — these are genuine, pre-existing
content gaps for the author to address. This file is excluded from the
built site via `exclude_docs:` in `mkdocs.yml`.

## Missing social preview images

- **No cover image anywhere in the repo.** `docs/index.md` has no `image:`
  frontmatter, and there is no `cover.png`/`cover.jpg` file in `docs/img/`.
  `bk-check-social-cover` requires the cover image to resolve to an actual
  `cover.png` file — none currently exists. The existing images in
  `docs/img/` (`logo.png`, `train.jpg`, `train2.jpg`,
  `book-building-workflow.png`, `license.png`) don't look like an intended
  cover shot, so picking one would be a content decision, not a mechanical
  fix. Add a real `docs/img/cover.png` and wire `image: img/cover.png` (plus
  `social: {cards: false}`) into `docs/index.md`'s frontmatter.
- **`docs/sims/tour-map/index.md`, `docs/sims/tartan-generator/index.md`,
  and `docs/sims/template/index.md`** all have `image: img/cover-preview.png`
  frontmatter (leading-`/` bug fixed by this migration), but
  `docs/img/cover-preview.png` does not exist on disk. Each of these pages
  needs a real screenshot generated and saved at that path, or the
  frontmatter re-pointed at a real image.
- **`docs/sims/waypoint-map-visualizer/index.md`** has no frontmatter at
  all (no `title`, `description`, `image`, or `social` keys), unlike its
  sibling sim pages. It is reachable from `nav:` and builds fine on both
  MkDocs and Zensical, but has no social preview card.

## Unfilled scaffold placeholder text

- **`docs/sims/tour-map/index.md`** still has the literal scaffold
  placeholder `title: A title under 60 characters.` and
  `description: A description under 110 characters.` — this is a real,
  built MicroSim (confirmed working live), not a template page, so these
  should be replaced with real copy. Found via a live visual spot-check:
  the deployed page's browser tab title reads "A title under 60
  characters." verbatim.
- **`docs/sims/tartan-generator/index.md`** has a real `title:` but still
  has the placeholder `description: A description under 110 characters.`
