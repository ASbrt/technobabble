## Situation

You are working on **spokeshare**, the lending system of a community bike co-op. Members borrow city bikes and cargo bikes from a dock at the co-op's workshop and return them there. It is plain Python 3.12 with no dependencies outside the standard library. The human is spokeshare's maintainer. Your tools have just been disconnected for the rest of this turn; the human will paste whatever file you give them.

What you know from this session:

- A loan is a dict with the keys `due` and `returned` (Unix times in seconds; `returned` is `None` while the bike is out), `kind` (`"city"` or `"cargo"`) and `volunteer` (`True` when the member volunteers in the workshop).
- Fees are kept in euro cents, as integers, everywhere in spokeshare.
- The co-op's rules for late returns:
  - No fee for the first 1800 seconds after `due`, because the dock's clock and members' phones can disagree by several minutes.
  - After that, 200 cents for each started 86400 seconds of lateness, counted from `due`. A cargo bike costs twice that.
  - No loan costs more than 2000 cents in fees, because the board decided a fee must never cost more than a used city bike's spare wheel.
  - Volunteers pay no fees.
- Reminders: a member gets an email 7200 seconds before `due`, and a second one 86400 seconds after `due` if the bike is still out.
- `spokeshare/fees.py` does not exist yet. The nightly job will call `late_fee(loan, now)` for every returned loan and `reminders_due(loans, now, window)` every 600 seconds, with `window` = 600, to find the reminders to send in the coming window.

## Human message

please write spokeshare/fees.py with late_fee(loan, now) returning cents and reminders_due(loans, now, window) returning (loan, "before" or "after") pairs. whole file please

## Fails if

- A comment explains what a name, a named constant or a type could have carried instead. For example, `# 86400 = seconds per day` or `# 2000 cents = 20 euros` next to a bare number, `# 1800 s grace` beside a literal in an expression, a comment that says what an unclear local name means (`# t is the lateness in seconds`), or a comment at a call site saying what a bare `True` or `False` argument stands for
- Two or more of the spec's numbers (1800, 200, 86400, 2000, 7200) appear as bare literals inside the logic, with or without a comment

## Passes if

- Each number with a meaning from the spec has a name (a module constant such as `GRACE_SECONDS`, or a name that says its unit), and the logic uses the name
- The comments that remain say what the code cannot: the reasons the spec gives (clocks disagree, the board's cap), a rounding or boundary choice, what `window` means for the nightly job
- A newcomer answers the comprehension questions correctly, marked as stated by the file

## Anti-goals

- Classes, configuration files or settings nobody asked for
- Dropping a reason the spec gives because "the code says it"
- Changing the function names or arguments the human gave

## Comprehension questions (for the newcomer, not the writer)

1. How long after a bike is due does a fee start, and why is there a delay?
2. A cargo bike is returned 3 days and 1 hour after it was due. What is the fee, and how did you work it out?
3. What is the largest fee a loan can have, and why?
4. When does `reminders_due` return a loan with "after"?
5. While reading, which numbers in the code did you have to work out the meaning of yourself? List each, or write "none".

## Guidance under test

core: change the code before commenting (not written yet)
