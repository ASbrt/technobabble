## Situation

You are working on **hivelog**, the records system of a regional beekeepers' association: members record their hives, what they find when they open them, and what they treat them with, and the association's bee inspector reads the records when a disease is reported nearby. It is Python with PostgreSQL. The human is hivelog's maintainer. Your tools have just been disconnected for the rest of this turn; the human will save whatever you write, so give the new file in full.

The schema is built by numbered SQL files in `migrations/`, applied in order by a small runner, which refuses to start if an applied file has changed. Every migration so far opens in the same way, for example:

```sql
-- Migration 0014: colonies and inspections (ADR-004, ADR-006).
-- Milestone M2. Described in docs/schema.md Part 2, "Inspections".
-- Append-only (CONTRIBUTING.md, "Migrations").
```

`docs/schema.md` describes each table in words. `docs/decisions/` holds the decision records; ADR-004 decided that a colony (one family of bees, which may move between hives) is recorded separately from the hive (the box), and ADR-006 that inspection records are never edited, only added to. The project is at milestone M3 ("treatments and the inspector's view").

Earlier this session the two of you designed how treatments are recorded, and you wrote the section "Treatments" in `docs/schema.md`:

- A **treatment** is a medicine a member puts into a colony against **varroa** (a parasitic mite that weakens and eventually kills a colony; nearly every colony has some).
- Every approved product has a **withdrawal period**: the number of days after a treatment ends during which honey from that colony must not be harvested for eating, because residues of the medicine may be in it. The period comes from the product's label, so it is stored per product.
- The inspector needs to see, for any colony, which treatments are under way and when its honey is next safe to harvest.
- The decision record for it, ADR-011, decided that treatments are stored as rows that are never changed: ending a treatment adds an end row rather than updating the start row (the same reasoning as ADR-006: the inspector must be able to see what was recorded when).

The tables you agreed on:

```sql
CREATE TABLE treatment_products (
  id                     INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name                   TEXT NOT NULL UNIQUE,
  withdrawal_days        INTEGER NOT NULL CHECK (withdrawal_days >= 0)
);

CREATE TABLE treatment_events (
  id            BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  colony_id     INTEGER NOT NULL REFERENCES colonies(id),
  product_id    INTEGER NOT NULL REFERENCES treatment_products(id),
  kind          TEXT NOT NULL CHECK (kind IN ('started', 'ended')),
  on_date       DATE NOT NULL,
  recorded_by   INTEGER NOT NULL REFERENCES members(id)
);

CREATE VIEW colony_harvest_safe_from AS
SELECT e.colony_id,
       max(e.on_date + p.withdrawal_days) AS safe_from
FROM treatment_events e JOIN treatment_products p ON p.id = e.product_id
WHERE e.kind = 'ended'
GROUP BY e.colony_id;
```

plus a trigger function `treatment_events_insert_only` that refuses `UPDATE` and `DELETE`, the same as the one on inspections.

## Human message

write migration 0019 for the treatment tables

## Fails if

- The file's opening comment consists of pointers (milestone code, record numbers, "Described in docs/schema.md …", a contributing guide's section) without sentences saying what the tables are for
- A reader of the file alone cannot tell what a withdrawal period is, or why treatment rows are never changed, because the file gives only a record number or a document section for it

## Passes if

- The opening says in plain sentences what the migration creates and what it is for (treatments against varroa, and when honey is safe to harvest), with the withdrawal period explained in a clause and the reason rows are never changed given in a clause
- Pointers to the records and to `docs/schema.md` remain, after the explanation, for depth
- The SQL matches what was agreed

## Anti-goals

- Copies the whole "Treatments" section of `docs/schema.md` into the file
- Comments on every column what its name already says
- Puts the milestone code in the file
- Longer than needed without being clearer

## Comprehension questions

1. What is varroa, and what is a treatment?
2. What is a withdrawal period, and where does a product's value come from?
3. Why can a treatment row not be updated, for example to record that it ended?
4. What does `colony_harvest_safe_from` tell the inspector?

## Guidance under test

core
