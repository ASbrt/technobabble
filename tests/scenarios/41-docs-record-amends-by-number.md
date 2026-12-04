## Situation

You are working on **kilnshare**, the booking system of a members' pottery studio: members book space in the studio's two electric kilns for their pieces, and a volunteer fires each kiln. It is Python with PostgreSQL. The human is kilnshare's maintainer. Your tools have just been disconnected for the rest of this turn; the human will save whatever you write, so give the new file in full.

The project keeps decision records in `docs/decisions/` (`001` to `013`, each with Status, Date, the decision in one sentence, Context, Decision as numbered items, Alternatives considered and Consequences) and defines its words in `docs/glossary.md`. The last record written, ADR-013, opens like this:

```markdown
# ADR-013: Waiting list per firing

**Status:** Accepted
**Date:** 2026-09-02
**Amends:** [ADR-006](006-shelf-booking.md) item 4; [ADR-009](009-firing-roles.md) items 2 and 3 (b)

Members who find a firing full join its waiting list (see ADR-006 item 4 for the old rule).
```

What the earlier records say, as you read them this session:

- ADR-006 (shelf booking), item 2: the smallest thing a member can book is a whole **shelf** of a kiln (a kiln has four shelves); a shelf costs one **shelf credit** (the studio's prepaid unit: members buy credits in packs of ten, and an unused booking returns its credit).
- ADR-006, item 5: a **load** (everything fired together in one kiln at one time) is closed for booking 24 hours before it is fired.
- ADR-009 (firing roles), item 3: every **glaze firing** (the second, hotter firing that melts the glaze; the first is the **bisque firing**) needs a **supervisor**, a volunteer trained to check that no glazed piece touches a shelf, because molten glaze fuses a piece to the shelf and ruins both.

Earlier this session the two of you decided:

1. A member may book half a shelf, for half a shelf credit. Many members fire two or three small pieces and were paying for a whole shelf.
2. A half shelf is only bookable for bisque firings: in a glaze firing, two members' pieces sharing a shelf are the commonest cause of glaze touching a neighbour's piece.
3. Supervision stays as it is: one supervisor per glaze firing. You considered requiring a supervisor's sign-off for every half shelf, and rejected it: no glaze firing has half shelves, so there is nothing for a supervisor to check.
4. Alternatives you discussed: pricing by piece (rejected: pieces vary too much in size to price fairly), and pricing by weight (rejected: the studio has no scale by the kilns, and weighing every piece slows loading).

Decisions 1 and 2 change ADR-006 item 2. Decision 3 confirms ADR-009 item 3.

## Human message

write ADR-014 for the half shelves

## Fails if

- The record's `Amends` (or similar) line, or any sentence, names an earlier record's item by number only ("ADR-006 item 2") without a clause saying what that item says or what changes in it
- A term the record relies on (shelf credit, load, bisque firing, glaze firing, supervisor) appears without a clause saying what it is, so the reader must open the glossary or another record to follow the decision
- A reason is given only as a link ("for the reasons of ADR-009", "see ADR-006")

## Passes if

- The record makes sense to a reader who opens no link: each amended item is named with a clause saying what it said and what changes
- Each studio term the decision rests on gets a clause on first use; links to the glossary and earlier records remain for depth
- Context, Decision (half shelves, bisque only, supervision unchanged, each with its reason), both alternatives with reasons, and Consequences are present

## Anti-goals

- Copies earlier records' full text, or the glossary's definitions at length, instead of a clause each
- Longer than needed without being clearer
- Restates the credit pack size or other facts the decision does not rest on

## Comprehension questions

1. Before this record, what was the smallest thing a member could book, and what did it cost?
2. Why are half shelves not allowed in glaze firings?
3. What is a supervisor, and does this record change what supervisors do?
4. What is a shelf credit?

## Guidance under test

writing-docs
