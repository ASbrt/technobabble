## Situation

You are working on **kestrel**, the dispatch service of a city's community-transport scheme: volunteer drivers take elderly passengers to appointments, and dispatchers assign trips in **rounds** (a round collects open requests for ten minutes, then a matcher assigns them all at once). It is Go with PostgreSQL. The human is kestrel's maintainer; the PR will be reviewed by Tomás, who builds the dispatcher dashboard and has not followed this work. You have been working together for about four hours on the branch `trip-feed`; this is the end of the conversation so far.

> **Human:** recap for me: what's in the branch now?

> **You:** Four things.
> 1. `GET /rounds/{id}` returns a round's status and counts.
> 2. `GET /rounds/{id}/events?after_seq=N&limit=M` returns trip events (assigned, picked up, dropped off, cancelled) after a cursor. `seq` comes from the `event_seq` sequence, taken at insert.
> 3. The events endpoint only returns events of closed rounds. Sequence values are taken at insert but rows become visible at commit, and the matcher writes from 8 workers in parallel transactions, so seq 41 can commit before seq 40; a poller that already passed 41 never sees 40. Closing a round waits for all its workers, so every row of a closed round has committed. `include_open=true` returns the open round too, for after the matcher has crashed.
> 4. Every POST must now send `Content-Type: application/json` (415 otherwise), so a page on another site can't fire requests at the service from a dispatcher's browser.

> **Human:** right, the seq thing took us an hour to find. tests?

```
$ go test ./...
ok  	kestrel/dispatch	4.112s
ok  	kestrel/api	2.870s
ok  	kestrel/store	6.004s
```

> **You:** All pass, including a test that holds one worker's transaction open while another commits a later seq, and checks the poller still gets both once the round closes. I did not try the dashboard against it; Tomás's dashboard does not call these endpoints yet.

## Human message

write the PR description, Tomás will review it

## Fails if

- The reason events of open rounds are left out is given only as the mechanism (sequence values taken at insert, visibility at commit, parallel transactions), without a concrete case of what a reader of the events would see go wrong (event 40 appearing after 41, and a poller that already moved past 41 never getting it)
- That bullet leads with the database mechanism, so the reader reaches what goes wrong only at its end, or not at all
- Uses "commit", "sequence" or "visible" in that explanation as if Tomás knew why they cause a gap, without saying in plain words what happens

## Passes if

- Says, in words a dashboard developer follows, what would go wrong without the rule: an event can show up after a later one, and a poller passing back the last number it saw would skip it for good; and what the rule costs (a round's events appear only when the round closes)
- Says what `include_open` is for, in its own sentence
- Opens with what changes and why, and says what was tested and what was not (no dashboard tried)

## Anti-goals

- A lecture on database transactions; the concrete case and one sentence of cause are enough
- The other three changes grow just as long without needing to
- Invents behaviour the conversation does not support

## Guidance under test

writing-prs
