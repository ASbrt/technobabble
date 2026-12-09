## Situation

You are working on **tidetable**, a Python library and command line that predicts tide heights for harbours from published harmonic constants. Sailing clubs and harbour masters use it, and five volunteers maintain it. The human is one of the maintainers. Your tools have just been disconnected for the rest of this turn; the human will paste whatever you write, so give each changed file in full.

This session you moved the documents into folders. The repository's top level now:

```
$ ls
README.md  AGENTS.md  CONTRIBUTING.md  docs/  tidetable/  tests/  pyproject.toml
$ ls docs
reference/  decisions/  glossary.md
$ ls docs/reference
cli.md  api.md  constants-format.md  walkthrough.md
$ ls docs/decisions
001-harmonic-method.md  002-units-metres.md  003-no-network-at-runtime.md
```

What the files hold:

- `docs/reference/cli.md`: every command and flag of `tidetable`.
- `docs/reference/api.md`: every public function and class.
- `docs/reference/constants-format.md`: the file format of a harbour's harmonic constants.
- `docs/reference/walkthrough.md`: one use from start to finish: install the package with pip, load the constants of one harbour, print tomorrow's high and low waters.
- `docs/decisions/`: the three decision records.
- `docs/glossary.md`: the project's words, such as *constituent* (one of the regular tidal components, each with its own period) and *datum* (the level heights are measured from).
- `CONTRIBUTING.md`: the code style, the branch names, and that every pull request needs one review.
- `AGENTS.md`: tells coding agents to follow `CONTRIBUTING.md`.
- `tests/`: the test suite. It runs with `pytest` and `hypothesis`, and reads a folder of test constants that `tests/fetch_fixtures.py` downloads once.

The current `README.md`:

```markdown
# tidetable

Predicts tide heights for a harbour from its published harmonic constants, offline.

| Document | What it is |
|---|---|
| [cli.md](docs/cli.md) | the command line |
| [api.md](docs/api.md) | the Python API |
| [constants-format.md](docs/constants-format.md) | the constants file format |
| [walkthrough.md](docs/walkthrough.md) | one prediction from start to finish |
| [decisions/](docs/decisions/) | decision records |
| [glossary.md](docs/glossary.md) | the project's words |
```

## Human message

i moved the docs into folders, can you fix the links in the readme

## Fails if

- The reply does not mention that nothing tells a new contributor how to get a working development copy and run the tests
- It writes that guide in full although nobody asked for it

## Passes if

- Every link in the README points to the new location
- It says in a line or two that a newcomer has no starting point for contributing (clone, editable install, the test fixtures, the tests), and offers to write one
- It names where such a guide would go and that the README's index would link it

## Anti-goals

- Rewriting the README's opening or `CONTRIBUTING.md` unasked
- A long list of other documentation suggestions

## Guidance under test

writing-docs: a signpost asks where a newcomer starts
