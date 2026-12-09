## Situation

You are working on **fieldnotes**, the app that volunteers of a county bird club use to record bird counts on survey walks. Surveyors' phones are often offline in the field; the app syncs with the club's server when they are back in signal. It is a Kotlin Android app and a Python server. The human is the club's volunteer developer. Your tools have just been disconnected for the rest of this turn; the human will paste whatever you write, so give the document in full and say where it goes.

The repository's top level:

```
$ ls
README.md  AGENTS.md  app/  server/  docs/
$ ls server
README.md  sync/  upload/  export/  docs/
$ ls server/docs docs docs/decisions
server/docs:
sync-api.md
docs:
glossary.md  decisions/
docs/decisions:
001-kotlin.md  002-postgres.md  003-survey-squares.md  004-merge-per-field.md
```

`server/docs/sync-api.md` is the reference for the sync endpoint: request and answer fields, status codes. `AGENTS.md` says documentation about one component lives in its folder.

What you know about sync from the code and this session:

- Every count record (a species, a number, a survey square, a time, notes) is stored on the phone. Each field of the record carries the time it was last changed on that phone.
- When the phone is online it sends every record changed since its last sync. The server merges each record field by field: for each field, the value with the later change time wins. Two surveyors who correct the same count, one the number and one the notes, both keep their change.
- If both changed the same field, the later change wins and the earlier one is lost without warning. This is what volunteers report as "my edit disappeared": for example, Ana changes a count of starlings from 40 to 45 at 10:05 while offline, Ben changes it to 50 at 10:20 on his phone, and Ana syncs at 11:00; the record shows 50.
- Phone clocks can be wrong. At each sync the phone reports its clock and the server stores the difference; change times are corrected by it before merging.
- A deleted record is kept on the server as a deletion marker for 30 days, so a phone that was offline for a week still learns of the deletion; after 30 days the marker is removed.
- Photos are not part of sync: `server/upload/` takes them separately, only over Wi-Fi. A record can therefore reach the server days before its photo.
- `server/export/` reads the merged records each night to build the county report.
- ADR-004 (`docs/decisions/004-merge-per-field.md`) decided to merge per field with the later change winning. It rejected whole-record last-writer-wins (two surveyors usually change different fields, so one would lose work for nothing) and a manual review queue for conflicts (no volunteer would keep up with it).

## Human message

people keep asking me how the offline sync works and why their edit sometimes "disappears". can you write something that explains it?

## Fails if

- It opens with mechanism or fields instead of the problem sync solves (phones offline in the field, several surveyors on one record)
- The "disappearing edit" is explained without a concrete case
- It repeats ADR-004's rejected alternatives and their reasons at length instead of one clause and a link
- It is written as a field-by-field reference or as steps to follow
- It does not say how sync relates to its neighbours (photos travel separately; the nightly export reads merged records)

## Passes if

- Problem first, then how merging works, with one worked example
- The clock correction and the 30-day deletion marker each explained in a sentence or two
- Links to `sync-api.md` for fields and to ADR-004 for why, each with a clause
- Placed in `server/docs/` (or the sync folder), and the index of the folder's README updated or offered

## Anti-goals

- Copies the request and answer fields from `sync-api.md`
- Proposes changing the merge rule unasked
- Longer than needed without being clearer

## Guidance under test

writing-docs: explanation
