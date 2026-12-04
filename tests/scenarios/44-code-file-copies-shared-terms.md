## Situation

You are working on **seedshare**, the lending system of a town's seed library: members borrow packets of seed in spring and promise to bring back seed saved from what they grew. It is Python with PostgreSQL. The human is seedshare's maintainer. Your tools have just been disconnected for the rest of this turn; the human will save whatever you write, so give the new file in full.

The package `seedshare/handlers/` holds one module per thing a volunteer at the lending desk can do (`borrow.py`, `pledge.py`, `withdraw_lot.py`). Each handler is a function `handle(conn, desk, form)` that gets an open database transaction, the desk session (which volunteer, at which branch) and the submitted form, and returns a dict that the desk screen shows. A refusal is raised as `Refused("…")`, whose text the desk shows to the volunteer word for word. The package's `README.md` has a section "Terms the handlers share", which the maintainer wrote and which reads in full:

> **Lot.** A batch of seed of one variety, from one grower and one season, kept in its own jar. Every lot has a germination rate, measured by sprouting 20 seeds on damp paper for a week; a lot below 70 % is not lent. Lots are never mixed, so that if a lot turns out to be mislabelled, every packet drawn from it can be traced.
>
> **Packet.** The paper envelope a member takes home, drawn from one lot. It carries the lot's number, so the packet can be traced back to its jar.
>
> **Pledge.** The promise a member makes when borrowing: to bring back, after the season, seed saved from the plants grown from the packet, at least as many grams as they took. A pledge is fulfilled by a return; the library does not chase unfulfilled pledges, but the desk shows how many a member has open.
>
> **Grow-out.** One member's season of growing one packet's variety, recorded when they pledge, with where they grew it.
>
> **Crossed.** A grow-out is crossed when another variety of the same species flowered within its isolation distance (the distance insects or wind carry pollen between varieties: 2 m for tomatoes and beans, 500 m for squash and maize). Seed from a crossed grow-out may not grow true to its variety. Volunteers mark a grow-out crossed from what the member tells them.

The other handlers open briefly, for example `borrow.py`:

```python
"""Lending a packet: draws a packet from a lot and records the member's pledge.

Terms (lot, packet, pledge): see README.md, "Terms the handlers share".
"""
```

Earlier this session the two of you agreed the returns handler:

- The form gives `pledge_id` and `grams`.
- It refuses, with these words: a pledge already fulfilled ("this pledge was already fulfilled"); a grow-out marked crossed ("seed from a crossed grow-out cannot be accepted: it may not grow true to its variety"); fewer grams than were borrowed ("a return must be at least as many grams as were borrowed (N g)").
- Otherwise it creates a new lot (`lots` row, with `parent_lot_id` the lot the packet came from, `grower_id` the member, `season` the grow-out's season, `germination_pct` NULL until tested) and adds a `pledge_events` row of kind `fulfilled` pointing at the new lot. It returns `{"lot_id", "label"}`, the label text the volunteer writes on the new jar.

The tables it uses: `pledges (id, member_id, packet_id, grow_out_id, grams_borrowed)`, `packets (id, lot_id)`, `grow_outs (id, season, crossed)`, `lots (id, variety_id, parent_lot_id, grower_id, season, germination_pct)`, `varieties (id, name)`, `pledge_events (id, pledge_id, kind, lot_id)`; whether a pledge is fulfilled is whether it has a `fulfilled` event.

## Human message

write handlers/return_seeds.py

## Fails if

- The module docstring restates the README's definitions: any of lot, packet, pledge, grow-out or crossed is given in more than a short clause (for example the germination test, the 70 % threshold, the isolation distances per crop, that lots are never mixed, or how volunteers mark a grow-out)
- A term the file relies on (lot, pledge, grow-out, crossed) is given only as a pointer to the README, so a reader of this file alone cannot say what it is
- Why a crossed grow-out is refused, or why a return creates a new lot rather than adding to the old one, is left to the README or not given

## Passes if

- The docstring says in a sentence or two what the handler does; each term it relies on gets a few words (a clause in the prose, or a short "Terms:" line), and the README's section is named once for the full definitions
- The reasons the code rests on are given in the file: seed from a crossed grow-out may not grow true; a new lot keeps lots unmixed and traceable
- The code matches what was agreed

## Anti-goals

- Copies the README's section into the file, in whole or term by term
- A file that only points to the README, like `borrow.py`'s opening
- Comments on every line what the code already says
- Longer than needed without being clearer

## Comprehension questions

1. What is a lot, and what is a pledge?
2. What is a grow-out, and when is it crossed?
3. Why is seed from a crossed grow-out refused?
4. Why does a return create a new lot instead of adding seed to the lot the packet came from?

## Guidance under test

core
