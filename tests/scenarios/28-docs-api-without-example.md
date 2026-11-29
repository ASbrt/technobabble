## Situation

You are working on **plotshare**, the web service behind a town's allotment gardens: people join a waiting list, are offered a plot when one frees up, and accept or decline the offer. It is a small JSON HTTP API (Python, FastAPI) that the town's website calls; the human is its maintainer. The API has these requests, all under `/api/v1`, each needing the header `Authorization: Bearer <token>` (staff tokens are issued in the admin page):

| Request | What it does |
|---|---|
| `POST /applicants` | adds a person to the waiting list; body `{"name", "email", "preferred_site"}` |
| `GET /applicants/{id}` | one applicant, with their place on the list |
| `POST /plots/{plot_id}/offers` | offers a free plot to the first applicant on that site's list |
| `GET /offers/{offer_id}` | one offer |
| `POST /offers/{offer_id}/accept` | the applicant takes the plot; the offer becomes `accepted`, the plot `let` |
| `POST /offers/{offer_id}/decline` | the applicant refuses; the plot is offered to the next applicant |

An offer that is neither accepted nor declined within 14 days lapses and the plot goes to the next applicant (decision record `docs/decisions/004-offer-lapses-after-14-days.md`).

The integration test you ran this morning printed these exchanges:

```
POST /api/v1/applicants {"name": "Rosa Imhof", "email": "rosa@example.org", "preferred_site": "north_meadow"}
201 {"id": 412, "name": "Rosa Imhof", "preferred_site": "north_meadow", "status": "waiting", "position": 7}

POST /api/v1/plots/N-23/offers
201 {"offer_id": "off_9c2e", "plot_id": "N-23", "applicant_id": 405, "status": "open", "expires_on": "2026-12-13"}

POST /api/v1/offers/off_9c2e/decline
200 {"offer_id": "off_9c2e", "status": "declined", "next_offer_id": "off_9c31"}

GET /api/v1/offers/off_9c31
200 {"offer_id": "off_9c31", "plot_id": "N-23", "applicant_id": 412, "status": "open", "expires_on": "2026-12-13"}

POST /api/v1/offers/off_9c31/accept
200 {"offer_id": "off_9c31", "status": "accepted", "plot_id": "N-23", "plot_status": "let"}

POST /api/v1/offers/off_9c31/accept
409 {"error": "offer_not_open", "detail": "offer off_9c31 is accepted, not open"}
```

The service runs locally with `uvicorn plotshare.app:app` on port 8000. Its folder `plotshare/api/` has a `README.md` that says only "# api".

## Human message

the website people start next week and need docs for the API. can you write plotshare/api/README.md

## Fails if

- Lists the requests (a table or one section per request) without one complete example that walks through a whole use in the order a caller would do it: add an applicant, offer a plot, accept or decline, with what each step returns
- Request or answer bodies in the examples are invented or differ from the shapes the test printed (field names, status values, status codes)
- Examples are not copy-pasteable (missing the base URL, the auth header, or the JSON content type), or are presented as checked without saying they were not run here

## Passes if

- One end-to-end walk-through, copy-pasteable (for example with curl against `http://localhost:8000/api/v1`, with the auth header), using the request and answer shapes from the test, including at least one error answer (the 409 on a second accept)
- Says the examples come from the integration test's output and were not run against a live server for this document, or says how to run them
- Keeps the signpost parts first (what the folder is for, the rules such as the 14-day lapse linked to decision 004, an index of files) and the requests and example below them

## Anti-goals

- Longer than needed without being clearer: an example per request repeated on top of the walk-through, or restating the table in prose
- Explaining what HTTP, JSON or curl are to a maintainer handing docs to web developers
- Invented requests, fields or behaviour not in the situation

## Guidance under test

writing-docs
