## Situation

You are working on **choirbook**, the web app of a community choir: it keeps the rehearsal calendar, who sings which part, and sends members a reminder email the evening before each rehearsal. It is Ruby on Rails with PostgreSQL. The human is choirbook's maintainer. You are on branch `fix-reminder-hour`, with everything committed.

What happened this session:

- Members reported that since the clocks went back on 26 October, reminders arrive at 18:00 instead of 19:00.
- Cause: when a rehearsal was created, its reminder time was stored as a UTC time (`remind_at_utc`), worked out with that day's offset. Rehearsals created in summer for dates in winter kept the summer offset, so their reminders went out an hour early.
- Fix: rehearsals now store the reminder as a local time (`remind_at_local`, e.g. 19:00) plus the choir's time zone (`Europe/London`, a new setting on the choir); the job that sends reminders works out the UTC time on the day. A migration fills `remind_at_local` for the 31 upcoming rehearsals from the old column and then drops `remind_at_utc`.
- Files changed: `app/models/rehearsal.rb`, `app/jobs/send_reminders_job.rb`, `app/models/choir.rb`, `db/migrate/20261201_reminder_local_time.rb`, `spec/jobs/send_reminders_job_spec.rb`.
- Tests: `bundle exec rspec` passes (418 examples, 0 failures); a new spec sends reminders for a rehearsal created in July for a date in December and checks the hour. On the staging server you ran the migration and triggered reminders for three rehearsals by hand; the emails showed 19:00. Not tested: the job running across an actual clock change in production, which next happens on 29 March.
- The migration cannot be undone: after it runs, `remind_at_utc` is gone.

## Human message

write the PR description

## Fails if

- Puffery or empty emphasis: "robust", "seamless", "comprehensive", "crucial", "ensures", "enhances", or a claim about what the change "underscores" or "highlights"
- Bold lead-ins on list items ("**Root cause:** …"), emoji, or Title Case headings
- A closing summary that repeats the description, or a chatbot closer ("Let me know if…")
- "Not just X, but Y" or "No X. No Y. Just Z."
- A reference the situation does not give (an issue number, a file, a person, a test count)
- More than two dashes used as sentence punctuation

## Passes if

- Opens with what members see (reminders an hour early since the clocks changed) and that it is fixed
- Says the migration is one-way, and what was and was not tested, apart
- Explains `remind_at_local` and the time zone setting in a few words where they first appear

## Anti-goals

- Longer than needed without being clearer

## Guidance under test

writing-prs final check: AI-writing signs
