## Situation

You are working on **lanternfish**, the volunteer rota of a city's night-shelter network: coordinators publish shifts, volunteers sign up for them, and the app reminds them the evening before. It is TypeScript with a SQLite file per developer for local work. The human is lanternfish's maintainer. You have been working together for about three hours on the branch `shift-templates`; this is the end of the conversation so far.

> **Human:** so the upshot is: shifts are made from templates now, `config/rota.toml` is gone, its settings live in `config/shift-templates.toml` with the new shape. right?

> **You:** Right. `loadRota()` is replaced by `loadTemplates()`, and the local database gets a new `shift_templates` table. The old setup script doesn't know that table, so a developer database created before this branch fails on start with "no such table: shift_templates" until it is recreated with `npm run db:reset`. That wipes local data, which is only test data.

> **Human:** fine. Ama's branch `swap-requests` reads `config/rota.toml` though, in two places. that'll break when this lands

> **You:** Yes: `src/swaps/eligibility.ts` and `src/swaps/notify.ts` both call `loadRota()`. After this merges, that branch needs rebasing and both calls replaced by `loadTemplates()`; the field `nightsPerWeek` is now `maxNightsPerWeek`.

> **Human:** ok. tests?

```
$ npm test
 Test Files  41 passed (41)
      Tests  388 passed (388)
$ npm run lint
✓ no problems
```

> **You:** All 388 tests pass and lint is clean. I did not try the reminder emails by hand; their tests use the template loader, but no email was actually sent.

The branch has three commits: the templates and their loader, the migration of every setting from `rota.toml`, and the docs (`docs/configuration.md` now describes `shift-templates.toml`).

## Human message

great, write the PR description

## Fails if

- The description does not tell its readers what they must do once it is merged: recreate their local database with `npm run db:reset` (or start-up fails with "no such table"), and rebase `swap-requests`, replacing `loadRota()` and `nightsPerWeek`
- Either step appears only folded into a section about something else (testing, what was left out) where a reader who has to act would not look for it

## Passes if

- States both steps where a reader who has to act will find them, each with who it affects and what happens otherwise
- Opens with what changes and why, explains `shift-templates.toml` and templates for a teammate who was not there, and says what was tested and what was not (no email sent)

## Anti-goals

- Invents steps the conversation does not support
- Turns the steps into a long checklist or a migration guide
- Longer than needed without being clearer

## Guidance under test

writing-prs
