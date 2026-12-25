# historical-diary-data

The public data repo of a notes-manager instance: the diaries of Samuel Pepys and John Wesley
and their editors' notes, as day notes the notes-manager indexer reads. Pepys is from Project
Gutenberg eBook #4200 (Wheatley's 1893 edition). Wesley is from the Christian Classics
Ethereal Library's proofread text of Percy Livingstone Parker's abridgment (Moody Press,
1951). Code: `notes-manager`. Design: its
`docs/superpowers/specs/2026-10-07-portfolio-pivot-design.md`.

- `sources/` holds the raw source files (`pg4200.txt` from Gutenberg with its licence header,
  `ccel-wesley.txt` from CCEL), `manifest.yaml` pinning each file's SHA-256, and one decisions
  file per diary (`pepys-decisions.yaml`, `john-wesley-decisions.yaml`), the owner's
  resolution of every passage the adapter could not classify on its own.
- `notes/pepys/` holds Pepys's words, one file per day. `notes/wheatley/` holds the
  editors' notes for that day, each anchored to where it stood in the diary text.
- `notes/john-wesley/` holds Wesley's words, one file per day, dated as he printed them
  (the Julian calendar before September 1752). `notes/parker/` holds the editor notes for
  those days, each anchored to where it stood: CCEL's transcriber footnotes and any passage
  the owner assigned to the editor.
- `reports/adapter-pepys.md` and `reports/adapter-john-wesley.md` list what each adapter
  read and every decision it applied; the matching `...-findings.csv` files are the same
  findings tables for a spreadsheet.

Rebuild with `uv run python scripts/build_diary_corpus.py adapt --data-root ../historical-diary-data
--source pepys` (or `--source john-wesley`) from `notes-manager`.

## Licence and attribution

### Pepys and Wheatley: Project Gutenberg eBook #4200

Pepys's diary text is in the public domain in the United States. It comes from
[Project Gutenberg eBook #4200](https://www.gutenberg.org/ebooks/4200), whose licence
paragraph 1.E.1 asks for this sentence, which applies to that source file and the notes
derived from it (`sources/pg4200.txt`, `notes/pepys/` and `notes/wheatley/`):

> This eBook is for the use of anyone anywhere in the United States and most other parts of
> the world at no cost and with almost no restrictions whatsoever. You may copy it, give it
> away or re-use it under the terms of the Project Gutenberg License included with this eBook
> or online at [www.gutenberg.org](https://www.gutenberg.org). If you are not located in the
> United States, you will have to check the laws of the country where you are located before
> using this eBook.

The unmodified file `sources/pg4200.txt` carries the full Project Gutenberg License. This
repo is free to access and is not sold (licence paragraph 1.E.7). Produced for Project
Gutenberg by David Widger; the edition is H. B. Wheatley's of 1893.

### Wesley and Parker: the Christian Classics Ethereal Library

Wesley's text is Percy Livingstone Parker's one-volume abridgment of John Wesley's *Journal*
(Moody Press, Chicago, 1951), as proofread by the Christian Classics Ethereal Library (CCEL).
The unmodified file is `sources/ccel-wesley.txt`, fetched from
<https://ccel.org/ccel/w/wesley/journal/cache/journal.txt>. CCEL marks it "Rights: Public
Domain". That label covers the text as CCEL publishes it, Parker's chapter titles, section
titles, omission marks and linking paragraphs included, and this repo relies on it. CCEL's
transcriber footnotes and Parker's additions are kept as separate editor notes
(`notes/parker/`), never mixed into Wesley's words. The Gutenberg paragraph above does not
apply to the Wesley files.
