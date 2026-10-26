# historical-diary-data

The public data repo of a notes-manager instance: Samuel Pepys's diary and its editors'
notes, from Project Gutenberg eBook #4200 (Wheatley's 1893 edition), as day notes the
notes-manager indexer reads. Code: `notes-manager`. Design: its
`docs/superpowers/specs/2026-10-07-portfolio-pivot-design.md`.

- `sources/` holds the raw Gutenberg file with its licence header, `manifest.yaml` pinning
  its SHA-256, and `pepys-decisions.yaml`, the owner's resolution of every passage the
  adapter could not classify on its own.
- `notes/pepys/` holds Pepys's words, one file per day. `notes/wheatley/` holds the
  editors' notes for that day, each anchored to where it stood in the diary text.
- `reports/adapter-pepys.md` lists what the adapter read and every decision it applied;
  `reports/adapter-pepys-findings.csv` is the same findings table for a spreadsheet.

Rebuild with `uv run python scripts/build_diary_corpus.py adapt --data-root ../historical-diary-data
--source pepys` from `notes-manager`.

## Licence and attribution

The diary text is in the public domain in the United States. It comes from
[Project Gutenberg eBook #4200](https://www.gutenberg.org/ebooks/4200), whose licence
paragraph 1.E.1 asks for this sentence, which applies to the source file and the notes
derived from it:

> This eBook is for the use of anyone anywhere in the United States and most other parts of
> the world at no cost and with almost no restrictions whatsoever. You may copy it, give it
> away or re-use it under the terms of the Project Gutenberg License included with this eBook
> or online at [www.gutenberg.org](https://www.gutenberg.org). If you are not located in the
> United States, you will have to check the laws of the country where you are located before
> using this eBook.

The unmodified file `sources/pg4200.txt` carries the full Project Gutenberg License. This
repo is free to access and is not sold (licence paragraph 1.E.7). Produced for Project
Gutenberg by David Widger; the edition is H. B. Wheatley's of 1893.
