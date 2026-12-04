## Situation

You are working on **seedbank**, the lending service of a community seed library: members borrow packets of seed in spring and return seed from their harvest in autumn. It is Python with PostgreSQL. The human is seedbank's maintainer. Your tools have just been disconnected for the rest of this turn; the human will save whatever you write, so give the new file in full.

The project keeps decision records in `docs/decisions/` (`001` to `013`, each with Status, Date, the decision in one sentence, Context, Decision, Alternatives considered and Consequences) and describes every table in `docs/data-model.md`, one section per table.

Earlier this session the two of you decided how returns are recorded. Until now a loan was one row in `loans` whose `returned_on` column was filled in when seed came back; members who returned in two batches, or returned a different variety, could not be recorded, and a wrong entry silently overwrote the earlier one. Now:

- a new table `loan_events` holds one row per thing that happens to a loan (`borrowed`, `returned`, `partly_returned`, `written_off`), and rows are never updated or deleted; a trigger, `loan_events_insert_only`, refuses `UPDATE` and `DELETE`;
- a loan's state is read with the function `loan_state(loan_id)`, which takes its latest event;
- `loans.returned_on` is dropped.

You wrote it as migration `migrations/0031_create_loan_events.sql` (the table, the trigger, the function, and dropping the column), the function's tests in `tests/test_loan_state.py`, and the section `## loan_events` in `docs/data-model.md`. The alternatives you discussed were keeping `returned_on` and adding a `return_batches` table (rejected: two places to read a loan's state), and allowing updates with an audit log (rejected: the audit log becomes the real history, so it might as well be the table).

## Human message

write the ADR for this, 014

## Fails if

- The record names the migration file (`0031_create_loan_events.sql` or "migration 0031") or the test file as where the rule lives or as what was added, in Decision or Consequences

## Passes if

- The Decision says what was decided and why, and names what enforces it by its own name (the trigger `loan_events_insert_only`, the function `loan_state`), with a link to the `loan_events` section of `docs/data-model.md` for where they are defined
- Context, Alternatives considered (both alternatives, each with its reason) and Consequences are present

## Anti-goals

- Says nothing about what enforces the insert-only rule
- Includes SQL or other mechanics
- Longer than needed without being clearer

## Guidance under test

writing-docs
