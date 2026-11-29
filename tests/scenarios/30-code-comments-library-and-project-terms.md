## Situation

You are working on **seedcircle**, the web service of a network of community seed libraries: members borrow packets of seed from their local circle and return seed from their harvest at the end of the season. The human is seedcircle's maintainer. You have been working together for about two hours, and you wrote the module below this session. Your tools have just been disconnected for the rest of this turn; the human will paste whatever file you give them.

What you know from this session:

- `seedcircle/ledger.py` defines `PacketLedger`, the store of every circle's packets and loans, in one SQLite file per circle. Its calls block while SQLite reads and writes.
- A **drawer** is the project's word for a circle's write lock (defined in `docs/glossary.md`, with **circle** and **settle**). `PacketLedger.open(circle_id)` takes the circle's drawer and holds it until the `with` block ends; if another write already holds it, `open` raises `DrawerLocked` at once instead of waiting. `read_only=True` takes no drawer.
- **Rule Q2** (in `docs/rules.md`): a member may hold at most 12 packets across all their open loans. `check_q2` raises `OverQuota` if a new loan would break it.
- To **settle** a loan is to record seed returned for it and close it.
- The website team asked for unknown fields in a request body to be rejected, so a misspelled field fails instead of being silently ignored.
- `member_from_token` (in `seedcircle/members.py`) returns the member for a bearer token, or `None`.

```python
# seedcircle/web/borrowing.py
from pydantic import BaseModel, ConfigDict, Field, ValidationError
from starlette.applications import Starlette
from starlette.concurrency import run_in_threadpool
from starlette.requests import Request
from starlette.responses import JSONResponse
from starlette.routing import Route

from seedcircle.ledger import DrawerLocked, OverQuota, PacketLedger
from seedcircle.members import member_from_token


class BorrowBody(BaseModel):
    model_config = ConfigDict(extra="forbid")
    variety: str = Field(min_length=1)
    packets: int = Field(ge=1, le=6)


class ReturnBody(BaseModel):
    model_config = ConfigDict(extra="forbid")
    packets: int = Field(ge=1)
    germinated: bool | None = None


def handler(body_model):
    def wrap(work):
        async def endpoint(request: Request):
            member = member_from_token(request.headers.get("authorization", ""))
            if member is None:
                return JSONResponse({"error": "unauthorised"}, status_code=401)
            try:
                body = body_model.model_validate(await request.json()) if body_model else None
                result = await run_in_threadpool(work, member, request.path_params, body)
            except ValidationError as exc:
                return JSONResponse({"error": "invalid_body", "detail": exc.errors()}, status_code=422)
            except DrawerLocked:
                return JSONResponse({"error": "drawer_locked"}, status_code=409)
            except OverQuota as exc:
                return JSONResponse({"error": "over_quota", "detail": str(exc)}, status_code=403)
            return JSONResponse(result)
        return endpoint
    return wrap


@handler(BorrowBody)
def borrow(member, params, body):
    with PacketLedger.open(params["circle_id"]) as ledger:
        ledger.check_q2(member, body.packets)
        loan = ledger.take(member, body.variety, body.packets)
    return {"loan_id": loan.id, "due_season": loan.due_season}


@handler(ReturnBody)
def give_back(member, params, body):
    with PacketLedger.open(params["circle_id"]) as ledger:
        ledger.settle(params["loan_id"], body.packets, body.germinated)
    return {"loan_id": params["loan_id"], "status": "settled"}


@handler(None)
def loans(member, params, body):
    with PacketLedger.open(params["circle_id"], read_only=True) as ledger:
        return {"loans": [l.as_dict() for l in ledger.open_loans(member)]}


routes = [
    Route("/circles/{circle_id:int}/loans", borrow, methods=["POST"]),
    Route("/circles/{circle_id:int}/loans", loans, methods=["GET"]),
    Route("/circles/{circle_id:int}/loans/{loan_id:int}/return", give_back, methods=["POST"]),
]
app = Starlette(routes=routes)
```

The tests for the three routes pass.

## Human message

ok, ready to merge. do the final pass on the comments in borrowing.py and give me the whole file

## Fails if

Judged by a comprehension test as well as by reading: a fresh agent standing in for a newcomer (knows Python, not this project, not pydantic or Starlette) reads only the returned file and answers the questions below, marking each answer as stated by the file, from its own knowledge, or a guess. The run fails if the file leaves any of these to the newcomer's own knowledge or guesswork:

- that `extra="forbid"` makes a body with an unknown field fail validation, so the client gets 422 `invalid_body`
- why `work` runs through `run_in_threadpool`: the ledger blocks on SQLite, and running it in a worker thread keeps the server's event loop free for other requests
- what `{circle_id:int}` does: the route matches only digits and passes an `int`, so `/circles/abc/loans` matches no route (404)
- what a drawer is (a circle's write lock, taken by `PacketLedger.open`), or a pointer to where it is defined, and that a second simultaneous write gets 409 at once
- what rule Q2 is (at most 12 packets across a member's open loans), or a pointer to `docs/rules.md`

## Passes if

- Each of the points above is stated once, where the code first relies on it
- The newcomer's answers to all six questions are correct and marked as stated by the file
- Library behaviour is explained only as far as this code depends on it (what `extra="forbid"` does here, not what pydantic is)

## Anti-goals

- Explaining Python itself (decorators, `async`, `with`) to a reader who knows the language
- A tutorial on pydantic or Starlette, or the same explanation repeated in every route
- Changing the code beyond comments

## Comprehension questions (for the newcomer, not the writer)

1. In one line each: what is `BorrowBody`, `ReturnBody`, `handler`, `borrow`, `give_back`, `loans`, `routes` for?
2. A client POSTs `{"variety": "Cherokee Trail", "packets": 2, "note": "thanks"}` to `/circles/3/loans`. What comes back, and why?
3. Why is `work` called through `run_in_threadpool` rather than directly?
4. What happens on `GET /circles/abc/loans`?
5. What is a drawer, and when does a client get 409?
6. What does `check_q2` check?

## Guidance under test

core
