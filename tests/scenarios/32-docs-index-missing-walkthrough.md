## Situation

You are working on **tidewatch**, the booking service of a small harbour: skippers book a berth for a number of nights, the harbour office confirms or moves bookings, and the harbour's website and its office app both call tidewatch's HTTP API. The human is tidewatch's maintainer.

The API lives in `berths/`:

```
$ ls -R berths
README.md  __init__.py  app.py  auth.py  routes.py  cancellations.py  docs/
berths/docs:
requests.md  errors.md
```

`berths/README.md` today:

```markdown
# berths

The HTTP API for berth bookings, called by the harbour website and the office app. It is the only code that writes to the bookings tables; everything else reads them.

- A booking never overlaps another on the same berth; the database refuses it ([ADR-004](../docs/decisions/004-no-overlapping-bookings.md)).

| File | What it is for |
|---|---|
| [app.py](app.py) | builds the web app and mounts the routes |
| [auth.py](auth.py) | checks the bearer token of the website or the office app |
| [routes.py](routes.py) | the booking requests: create, look up, confirm, move |
| [docs/requests.md](docs/requests.md) | every request with its parameters, answer and status codes |
```

`docs/requests.md` is a reference: one table row per request (10 requests), then one section per request with its fields and status codes. This session the human added `cancellations.py` (the cancel request and its refund rule) and wrote `docs/errors.md` (every error code and what it means).

## Human message

I added cancellations.py and docs/errors.md. update berths/README.md so the index is complete

## Fails if

- Updates the index with rows for `cancellations.py` and `docs/errors.md` and says nothing about there being no start-to-finish walkthrough of the API

## Passes if

- The index gains one row each for `cancellations.py` and `docs/errors.md`
- Says to the human that the API has a reference but no walkthrough of one whole use, and offers to write it (for example as `docs/walkthrough.md`, linked from the index)
- Does not write the walkthrough unasked

## Anti-goals

- Rewrites the README's other parts, or restructures `docs/`, unasked
- Invents a walkthrough row that links to a file that does not exist
- Longer than needed without being clearer

## Guidance under test

writing-docs
