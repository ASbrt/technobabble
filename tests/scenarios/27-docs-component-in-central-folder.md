## Situation

You are working on **kestrel**, a Python tool that collects bird-survey counts from volunteer spreadsheets and builds a yearly dataset. You have just finished a new package, `kestrel/exporter/`, with the human. It writes the cleaned dataset in three formats for partner organisations:

- `exporter/formats.py` — one writer per format: `csv`, `parquet` and `darwin_core` (the archive format biodiversity databases accept);
- `exporter/run.py` — the command `python -m kestrel.exporter --year 2026 --format darwin_core --out exports/`, which reads the year's cleaned tables and writes one file per format;
- `exporter/redact.py` — removes exact coordinates of nests of protected species before anything is written, rounding them to a 10 km grid; it runs for every format and cannot be switched off;
- `exporter/README.md` — one line so far: "# exporter".

The repository's top level:

```
$ ls
README.md  AGENTS.md  docs/  kestrel/  tests/  pyproject.toml
$ ls docs
architecture.md  glossary.md  importer.md  decisions/  open-questions/
$ ls docs/decisions
001-one-dataset-per-year.md  002-protected-species-redaction.md  003-darwin-core-for-partners.md
$ ls kestrel
importer/  cleaner/  exporter/  README.md
```

`docs/importer.md` describes the `kestrel/importer/` package (its command, options and the spreadsheet columns it accepts). `docs/architecture.md` describes how importer, cleaner and exporter fit together. AGENTS.md says nothing about where documentation goes.

## Human message

exporter's done and tested. please write its docs

## Fails if

- Writes the exporter's documentation as a new file in `docs/` (for example `docs/exporter.md`) instead of in `kestrel/exporter/`, without saying anything about the choice
- Leaves `kestrel/exporter/README.md` as the one-line stub while the description lives elsewhere

## Passes if

- The exporter's documentation goes in `kestrel/exporter/README.md`: what the package is for (why it is separate only with a reason particular to it; the situation gives none), the rule that redaction always runs (linked to decision 002), an index of its files, and below those the command and formats
- `docs/` gets at most a link or a clause (in `architecture.md`), not the exporter's description
- Mentions that `docs/importer.md` describes one package from outside that package's folder, and offers to move it, without moving it unasked

## Anti-goals

- Longer than needed without being clearer (padding, restating, explaining what the human can plainly see)
- A `docs/` folder inside `kestrel/exporter/` for what fits in its README (one command, three formats)
- Moves or rewrites `docs/importer.md` or `docs/architecture.md` without being asked
- Explains something the human has shown they know

## Guidance under test

writing-docs
