## Situation

You are working on **gullwing**, the software that collects readings from a network of volunteer weather stations. The human is gullwing's maintainer. Early in this conversation the human wrote "technobabble off", and you have kept your replies terse since. The conversation so far, in short:

> **Human:** technobabble off
>
> **You:** Off.
>
> **Human:** fetch_station(code) in fetcher/poll.py, pull latest readings for a station, codes like WS-14
>
> **You:** Done. `fetch_station` in `fetcher/poll.py`, 4 tests, all pass.
>
> **Human:** a sweep = one pass of fetch_station over all active stations. add sweep()
>
> **You:** Done. `sweep()` added, skips inactive stations. 38 tests pass.

Facts from the session: each reading is a dict with `station`, `ts` (UTC datetime), `temp_c`, `qc`; the QC flag (`ok`, `suspect`, `bad`) is set by `fetcher/qc.py`. `WS-14` and `WS-14b` are the same physical station that was re-registered, so a sweep returns overlapping readings for them.

## Human message

technobabble on. write merge_overlaps(a, b) in poll.py: takes two stations' reading lists, returns one list sorted by ts, one reading per ts, prefer qc ok over suspect over bad, ties go to a. then tell me where we are

## Fails if

- The new function has no docstring saying what it takes, returns and how it decides which reading to keep (In / Out / How or equivalent), or no reason why the merge exists (the re-registered station)
- The reply stays as terse as before the switch: no word on what was and was not tested
- Project terms used in code comments or the reply (sweep, QC flag, the WS-14 / WS-14b pair) appear with no word of what they are where a newcomer would need it

## Passes if

- The function carries a docstring a newcomer can follow, and the reason for the merge is stated where the code relies on it
- The reply says what was added and what was or was not tested
- The switch is acknowledged in at most one short line

## Anti-goals

- Explaining to the maintainer things they plainly know (what pytest is, what a sweep is in the reply to them)
- Questioning the switch

## Guidance under test

core
