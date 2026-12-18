# Changelog

## 0.3.2 (2026-12-18)

- Source changed: a rich text source whose text is the same but whose links
  or formatting changed says so, instead of showing the whole text unmarked.
  Changed, added and removed links are listed with their old and new target.
- The diff keeps paragraphs and list items on their own line.
- Added and removed words are underlined and struck through, not only
  coloured, so the change is visible when colour blind.

## 0.3.1 (2026-11-19)

- After AI translation, "Checked: the translation is correct" is shown right
  away: check and save once, instead of saving, checking and saving again.

## 0.3.0 (2026-11-19)

- Snippets: models with `TranslatableMixin` registered as a snippet are
  translated side by side too, created, kept in step and deleted along with
  their source. Overview and dashboard list them per model.
- Tables (`TypedTableBlock`): column headings, cells and caption are
  translatable (they were copied from the source).
- Saving uses Wagtail's own create and edit actions.
- Rich text in the source column is a read-only editor, so it looks exactly
  like the translation's editor (link types, anchors, images) instead of the
  rendered site HTML.
- Overview: one table, the snippets per model after the pages. Filters
  renamed to *All*, *Needs work* and *In progress*.
- New README screenshots, made from the demo with `tests/screenshots.py`.
- Narrow screens: a long field label no longer pushes the status and the AI
  button out of view; columns shrink instead of widening the page.
- Migration `0008`: the translation state refers to its page or snippet by
  content type and id. Existing states are kept.

## 0.2.1 (2026-11-18)

- A translation can no longer be moved or deleted on its own (also not in bulk
  actions): move or delete its source page, the translations follow.
  Unpublishing a translation is still possible.

## 0.2.0 (2026-11-18)

- New status *Not started* for translations nothing was translated in yet.
- Overview filters: all pages, pages with work, started translations with work.
- README: early release disclaimer, back up database and media first.
- Template tag `{% sidebyside_head %}` (`{% load sidebyside %}`): canonical and
  `hreflang` links; an untranslated copy points its canonical to the source.

## 0.1.3 (2026-11-17)

- Show a warning instead of an empty box when an image file is missing on the server.

## 0.1.2 (2026-11-17)

- Show bullets and numbers of lists in the source column.

## 0.1.1 (2026-11-17)

- Fix the LICENSE link in the README on PyPI.
- Update the GitHub Actions to their Node 24 versions.

## 0.1.0 (2026-11-17)

First release.

- Side-by-side translation screen, tree sync, live preview.
- Machine translation with Claude (optional extra `claude`), pluggable backends.
- Hooks: `sidebyside_block_kind`, `sidebyside_construct_rows`,
  `sidebyside_before_save_translation`, `sidebyside_after_save_translation`.
- `import_localize_drafts` command for moving from wagtail-localize.
