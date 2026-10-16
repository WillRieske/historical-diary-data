# diary-data

The public data repo of a notes-manager instance: Samuel Pepys's diary and its editors'
notes, from Project Gutenberg eBook #4200 (Wheatley's 1893 edition), as day notes the
notes-manager indexer reads. Code: `notes-manager`. Design: its
`docs/superpowers/specs/2026-10-07-portfolio-pivot-design.md`.

- `sources/` holds the raw Gutenberg file with its licence header, `manifest.yaml` pinning
  its SHA-256, and `pepys-decisions.yaml`, the owner's resolution of every passage the
  adapter could not classify on its own.
- `notes/pepys/` holds Pepys's words, one file per day. `notes/wheatley/` holds the
  editors' notes for that day, each anchored to where it stood in the diary text.
- `reports/adapter-pepys.md` lists what the adapter read and every decision it applied.

Rebuild with `uv run python scripts/build_diary_corpus.py adapt --data-root ../diary-data
--source pepys` from `notes-manager`.

The diary text is in the public domain. The file under `sources/` is distributed under the
Project Gutenberg License included in it.
