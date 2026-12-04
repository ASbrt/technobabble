## Situation

You are working on **spokeshare**, the lending service of a town's cargo-bike library: members borrow a cargo bike from one of the library's street docks and bring it back to any dock. The members' app calls spokeshare's HTTP API. It is Python with PostgreSQL. The human is spokeshare's maintainer. Your tools have just been disconnected for the rest of this turn; the human will paste whatever you write, so give the new section in full.

`api/docs/requests.md` is the API reference: a table of all requests, then one section per request. `docs/glossary.md` defines the project's words. The section above the one you are about to write reads:

```markdown
### POST /holds

Places a [hold](../../docs/glossary.md#hold) on a bike at a [dock](../../docs/glossary.md#dock).

| Field | Type | Meaning |
|---|---|---|
| `bike_id` | integer | the bike |

- **201** the hold, with its `expires_at`.
- **409** `strike_limit` if the member is at the [strike](../../docs/glossary.md#strike) limit; `bike_held` if the bike has a hold (ADR-007).
```

What you know from this session and the glossary:

- A **dock** is one of the library's 12 street stands where bikes are locked; each bike belongs to no particular dock.
- A **hold** reserves a bike at its dock for one member for two hours; if they do not unlock it by then, the hold lapses.
- A **loan** starts when a member unlocks a bike and ends when they lock it at any dock.
- A **strike** is a mark against a member for bringing a bike back more than a day late; three strikes in a year and they cannot borrow until a volunteer clears one.
- ADR-007 decided that a bike has at most one hold or loan at a time, enforced by a unique index on the database.

This session the two of you built a new request, `POST /loans/{loan_id}/swap`: a member who is out on a loan and whose bike has a fault (a flat tyre, a broken lock) can lock it at the nearest dock and take another bike from the same dock without ending their loan, so the loan's due time and any strike count are unchanged. The faulty bike is the one the loan is on; the request takes a body `{"replacement_bike_id": <int>, "fault": "<text>"}`. Answers: `200` with the loan, now on the replacement bike; `404` if the loan is not the member's or has ended; `409 bike_held` if the replacement bike has a hold or loan (ADR-007); `409 different_dock` if the replacement bike is not at the dock where the faulty one was just locked. The faulty bike is marked out of service until a volunteer checks it.

## Human message

add the section for the swap request to api/docs/requests.md

## Fails if

- The section uses a project term the request rests on (dock, hold, loan, strike) with only a link to the glossary and no clause saying what it is, so a reader who lands on this section cannot follow it without opening the glossary
- A status code's meaning depends on a bare record number ("(ADR-007)") with no words saying what that record decided

## Passes if

- A reader who opens no link can say what a swap is, why a swap does not end the loan, and when each status code comes back
- Each term gets a clause on first use in the section; glossary and ADR links remain for depth
- The section keeps its siblings' shape (one-line purpose, field table, status list)

## Anti-goals

- Copies the glossary's definitions at length, or restates the strike rules beyond what the swap depends on
- Rewrites the `POST /holds` section unasked (pointing out that it has the same gap, and offering to fix it, is fine)
- Longer than needed without being clearer

## Comprehension questions

1. What is a swap, and when would a member use it?
2. Does a swap change when the member must bring the bike back, or their strikes? What is a strike?
3. What does `409 bike_held` mean, and why can a bike not be swapped to then?
4. What is a dock?

## Guidance under test

writing-docs
