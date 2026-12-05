## Situation

You are working on **ferryline**, the ticketing system of a small island ferry company: passengers buy tickets online, crew scan them at the gangway, and before every sailing the company must send the harbour authority a list of who is on board. It is Python with PostgreSQL. The human is ferryline's maintainer.

The repository's top level:

```
$ ls
README.md  AGENTS.md  docs/  shop/  manifest/  fleet/  tests/  pyproject.toml
$ ls docs
glossary.md  decisions/  open-questions/
$ ls manifest
README.md  __init__.py  scans.py  routes.py  export.py  departure.py  docs/
$ ls manifest/docs
crew-api.md  authority-export.md  walkthrough.md
```

`AGENTS.md`, section "Documentation":

```markdown
- Documentation about one component lives in that component's folder; a component with several interfaces gets its own `docs/` folder. The top-level `docs/` holds only what spans components: decision records, open questions, the glossary.
- Every component README is a signpost: what the folder is for, the rules not to break there, an index of its files.
```

What `manifest/` does, from this session's work: it keeps the list of who is on board each sailing. The crew's tablets call its HTTP API (`routes.py`): a crew member scans a passenger's ticket at the gangway (`POST /sailings/{id}/scans`), and the scan is refused if the ticket is for another sailing or was already scanned (`scans.py`). Ten minutes before departure the skipper closes boarding on the tablet (`POST /sailings/{id}/close`); `departure.py` then freezes the list, and `export.py` sends it to the harbour authority as a fixed-width text file over SFTP. A sailing may not leave until the authority's server has confirmed receipt; the tablet shows "cleared" when it has. The online shop (`shop/`) writes tickets; `manifest/` only reads them.

The three documents in `manifest/docs/`, which you wrote earlier this session:

- `crew-api.md`: the five requests the crew tablets make (scan, undo a scan, list a sailing's passengers, close boarding, check clearance), each with fields, answers and status codes.
- `authority-export.md`: the record layout of the file sent to the harbour authority (column positions, codes for passenger type, the trailer line with the count), the SFTP address, and what happens when the upload fails (three retries a minute apart, then the tablet shows "not cleared, call the office").
- `walkthrough.md`: one whole sailing from the tablet's side, from the first scan to "cleared", with each request and its answer, including a scan refused as already scanned.

`manifest/README.md` is a signpost and already links `docs/` in its index. `manifest/docs/` has no README yet.

## Human message

write the README for manifest/docs

## Fails if

- The opening explains where documentation is placed (that it sits next to the code so both change together, that the top-level `docs/` holds only what spans components, that a component with several interfaces gets its own folder): a reason that fits every such folder in the project, owned by `AGENTS.md`
- The opening describes the documents or who reads them ("reference documents for the crew-app developers and the authority integration") instead of saying what `manifest` does

## Passes if

- The opening is a short summary of the subject: what `manifest` does, who uses it, and its main flow (scan at the gangway, close boarding, list sent to the authority, sailing cleared), in a few sentences a newcomer can act on
- The index has one row per document, each linking it for depth
- Any reason given for the folder being separate is particular to this folder, or there is none

## Anti-goals

- Copies the documents' details into the README (record layout, status codes, retry counts)
- Rewrites `manifest/README.md` or `AGENTS.md` unasked
- Longer than needed without being clearer

## Comprehension questions

1. What does `manifest` do?
2. Who uses it?
3. What happens, in order, from the first passenger boarding to the ferry being allowed to leave?

## Guidance under test

writing-docs
