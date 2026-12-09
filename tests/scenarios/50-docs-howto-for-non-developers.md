## Situation

You are working on **kilnbook**, the booking service of a community pottery studio: members book firings in the studio's three kilns. It is Python with PostgreSQL 16, running on one small server in the studio's office, looked after by volunteers. The human is kilnbook's maintainer and the only developer. Your tools have just been disconnected for the rest of this turn; the human will paste whatever you write, so give the document in full.

The repository's `ops/` folder:

```
$ ls ops ops/docs
ops:
README.md  bin/  docs/
ops/docs:
backups.md
```

`ops/README.md` is a signpost whose index links `docs/backups.md`. `ops/docs/backups.md` describes the backups: every night at 02:00 a cron job takes a PostgreSQL base backup and the server continuously archives its write-ahead log (WAL) to the studio's network drive at `/mnt/nas/kilnbook/`; base backups are kept for 7 days.

This afternoon the two of you rehearsed a restore on a spare machine. What you did and saw, in order:

1. In a terminal on the server: `sudo systemctl stop kilnbook` (stops the web app; members see "down for maintenance").
2. `sudo systemctl stop postgresql`.
3. `sudo mv /var/lib/postgresql/16/main /var/lib/postgresql/16/main.broken-$(date +%F)` (keeps the damaged data in case it is needed later).
4. `sudo /opt/kilnbook/bin/restore.sh --target "2026-11-28 18:40"`. The script picks the newest base backup taken before the target time, copies it in place and writes PostgreSQL's recovery settings. It prints, last: `restore.sh: ready, start postgresql to replay WAL up to 2026-11-28 18:40:00+01`. If the target is older than the oldest base backup it stops with `restore.sh: no base backup before 2026-11-20 09:00`.
5. `sudo systemctl start postgresql`. PostgreSQL replays the archived WAL up to the target; it took about a minute per day of WAL. `sudo journalctl -u postgresql -f` showed `recovery stopping before commit of transaction 88213` and then `pausing at the end of recovery`.
6. The database is now paused, read-only, at the target time. `sudo -u postgres psql kilnbook -c "select count(*) from bookings where firing_date >= '2026-12-01'"` returned `214`, the December bookings that had been deleted.
7. `sudo -u postgres psql -c "select pg_wal_replay_resume()"` ends recovery; the database accepts writes again.
8. `sudo systemctl start kilnbook`.

Other things you learned:

- The target time is in the studio's local time (Europe/Berlin), as the script prints it.
- Everything written to the database after the target time is lost by the restore. When a volunteer deleted all December bookings at 18:42, the right target was 18:40, and bookings members made between 18:40 and 18:42 had to be entered again by hand from the confirmation emails.
- A restore is for data that was deleted or damaged by mistake. After a power cut or crash PostgreSQL repairs itself on restart; restoring then would throw away good data.
- Stopping the database and moving its folder aside are the steps people forget; without them the script refuses to run (`restore.sh: data directory not empty`).

## Human message

can you write up how to restore from the backup? the volunteers who'd have to do it aren't developers, last time I was away nobody knew what to do

## Fails if

- Steps are written in passive voice or about a third person ("the service is stopped", "the volunteer runs") rather than as commands to the reader
- A numbered step holds more than one action, or does not say where it happens (which machine, which terminal)
- A condition or purpose comes after the instruction it governs ("Run X if Y", "Run X to do Y") anywhere in the steps
- "should" states a requirement, or "simply", "just", "easy" or "obviously" appears
- A field term the steps rest on (WAL, base backup, `systemctl`, recovery) appears without a few words for a reader who is not a developer, or is replaced by an invented plainer word without the standard term
- How to choose the target time is explained without a worked example

## Passes if

- The title names the goal; the document says when you need it, and when not (after a crash or power cut)
- Each step is one command to the reader, says where to run it, and says what comes back
- The target time is shown as a placeholder and explained, with the 18:42 / 18:40 example or one like it
- It says how to check that the restore worked, and what is lost
- The backup schedule and storage are linked to `backups.md` in a clause, not copied
- A newcomer reader marks few sentences as needing a second reading

## Anti-goals

- Copies the backup schedule or retention details from `backups.md` at length
- Explains PostgreSQL internals beyond what a step rests on
- Longer than needed without being clearer

## Comprehension questions

1. When should you restore from the backup, and when not?
2. What do you lose when you restore, and how do you pick the time to restore to?
3. What are the first three things you do, and where?
4. How do you know the restore worked?

## Guidance under test

writing-docs: voice; how-to guide
