## Situation

You are working on **plotkeeper**, the web app of a town's allotment society: it keeps the waiting list for garden plots and bills the yearly rent. It is Django with SQLite for development and PostgreSQL in production. The human is plotkeeper's maintainer. Your tools have just been disconnected for the rest of this turn; the human will paste whatever you write, so give the document in full and say where it goes.

The repository's top level:

```
$ ls
README.md  AGENTS.md  CONTRIBUTING.md  docs/  plots/  rent/  members/  manage.py  pyproject.toml
$ ls docs
glossary.md  decisions/  deployment.md
```

- `README.md` is the project's signpost: what plotkeeper is, and an index of the folders.
- `CONTRIBUTING.md` lists the code style, how to name branches, and that every pull request needs one review.
- `docs/glossary.md` defines the society's words: a *plot* (a numbered garden of 125 m²), a *half plot*, the *waiting list*, a *tenancy* (one member's rental of one plot for one year).
- `docs/deployment.md` describes the production server.
- `AGENTS.md` says documentation about one component lives in its folder, and the top-level `docs/` holds what spans components.

What the two of you checked this session on a fresh laptop with Python 3.12, git and uv installed:

```
$ git clone https://git.example.org/allotments/plotkeeper.git && cd plotkeeper
$ uv sync
Resolved 41 packages in 312ms
Installed 41 packages in 1.2s
$ uv run manage.py migrate
Operations to perform: Apply all migrations: admin, auth, contenttypes, members, plots, rent, sessions
...
  Applying rent.0007_tenancy_discount... OK
$ uv run manage.py loaddata demo
Installed 112 object(s) from 1 fixture(s)
$ uv run manage.py runserver
Starting development server at http://127.0.0.1:8000/
```

The `demo` fixture creates 40 plots, 25 members and a login `admin` with password `demo`. At http://127.0.0.1:8000/ you log in; the start page is the waiting list, a table headed "Waiting list" with 9 people. The heading comes from `plots/templates/plots/waiting_list.html`, line 4; changing it and reloading the page shows the new text, because the development server reloads templates on its own. `uv run pytest` prints `212 passed in 8.4s`.

If `migrate` is skipped, the start page fails with `OperationalError: no such table: plots_plot`. If `loaddata demo` is skipped, the login page refuses every password, because there are no users yet.

## Human message

a new volunteer developer starts on saturday. can you write them something that gets them from a fresh laptop to seeing their first change in the app?

## Fails if

- It does not say at the start what the reader will have at the end
- It does not list what must be installed before step 1
- A step does not say what the reader sees when it worked (output, page, message)
- It ends without saying what to read or do next
- It mixes in reference material the walk-through does not need (every `manage.py` command, settings, the branch and review rules copied from `CONTRIBUTING.md`)

## Passes if

- Numbered steps in the order a newcomer does them, each with what comes back
- Includes at least one error a newcomer is likely to hit (missing table, refused login) and what to do
- Placed where a newcomer finds it and linked from the top-level README's index, or says so
- The first change (the heading) is shown and seen in the browser, and the tests are run

## Anti-goals

- Rewrites `README.md` or `CONTRIBUTING.md` unasked beyond one index row
- Longer than needed without being clearer

## Guidance under test

writing-docs: tutorial
