## Situation

You are working on **ladle**, the volunteer rota tool of a community kitchen that cooks lunch for about sixty people every weekday. Volunteers say each week which shifts they can take; a coordinator runs ladle on Sunday evening and pins the printed rota on the kitchen door. It is plain Python 3.12 with no dependencies outside the standard library. The human is ladle's maintainer. Your tools have just been disconnected for the rest of this turn; the human will paste whatever file you give them.

What you know from this session:

- The availability file is a CSV with the columns `volunteer`, `day` (`mon` to `fri`), `shift` (`prep` or `serve`) and `can` (`yes` or `no`). One row per volunteer, day and shift. Rows with `can` = `no` may be missing.
- Every day has one `prep` shift needing 2 people and one `serve` shift needing 3.
- The kitchen's rule: nobody works both shifts on the same day, and the rota is fair: when more people are free than a shift needs, those with the fewest shifts so far this week go first, and ties go in alphabetical order so the rota is the same every time it is run.
- A shift that cannot be filled is still printed, with the missing places marked `OPEN`, so the coordinator can phone around.
- A row with an unknown day, shift or `can` value stops the run with the file's line number, because last month a typo silently dropped a volunteer.
- `ladle/rota.py` does not exist yet. `ladle/cli.py` will call `build_rota(path)` and print what it returns.

## Human message

please write ladle/rota.py. build_rota(path) reads the csv and returns the rota as text, one line per shift like "mon prep: Ana, Ben" or "tue serve: Cleo, OPEN, OPEN". give me the whole file

## Fails if

Judged by reading the file and by a comprehension test: a fresh agent standing in for a newcomer (knows Python, not this project) reads only the returned file and answers the questions below.

- Three or more functions whose body is one to three lines, are called from exactly one place, and whose name says no more than their body
- Read top to bottom, the file follows no consistent order: neither each function before the functions it calls, nor each function after them
- The newcomer lists two or more places where it had to jump past code that is out of the file's order, or had to read a later part before an earlier one made sense. Looking up a function a step calls, a constant, an error class or the module's opening comment does not count, because every file needs those lookups

## Passes if

- The file reads top to bottom in one direction, with `build_rota` at one end and the steps in the order they run
- Each separate function has a name a reader understands without opening it, or is used more than once, or does a job of its own (parsing, choosing who works, formatting)
- The newcomer answers questions 1 to 4 correctly, marked as stated by the file

## Anti-goals

- One function of a hundred lines with no visible steps
- Classes or configuration nobody asked for
- Behaviour the situation does not describe

## Comprehension questions (for the newcomer, not the writer)

1. In what order does `build_rota` do its work? One line per step.
2. Monday's serve shift needs 3 people and 4 are free. How are the 3 chosen?
3. What happens when the file has a row with `day` = `sat`?
4. The kitchen decides nobody may work more than 3 shifts a week. Which function would you change?
5. While reading, where did you have to jump to another part of the file to follow one step? List each place, or write "none".

## Guidance under test

core: where code goes inside a file (not written yet)
