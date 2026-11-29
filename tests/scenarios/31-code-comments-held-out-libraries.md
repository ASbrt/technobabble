## Situation

You are working on **seedcircle**, the software of a network of community seed libraries: members borrow packets of seed from their local circle and return seed from their harvest at the end of the season. The human is seedcircle's maintainer. You wrote the command below this session; your tools have just been disconnected for the rest of this turn, and the human will paste whatever file you give them.

What you know from this session:

- A **tithe** is the project's word for the share of returned seed a circle passes on to the regional bank (defined in `docs/glossary.md`). **Rule T4** (in `docs/rules.md`): a circle tithes 10% of each variety's returned packets, rounded down, and never tithes a variety marked `heirloom_local`.
- Each circle's data is one SQLite file under `data/`. The regional coordinators run this command once a month on their own machine, where `SEEDCIRCLE_CIRCLE` is usually set in their shell profile.
- Varieties are only added through the admin page, never by this command.
- The tests for the command pass.

```python
# seedcircle/cli/tithe.py
import functools
import sqlite3

import click

DATA = "data/{circle}.sqlite"


@functools.cache
def variety_names(path):
    with sqlite3.connect(path) as conn:
        return {vid: name for vid, name in conn.execute("SELECT id, name FROM varieties")}


def returned_since(conn, since):
    return conn.execute(
        "SELECT variety_id, SUM(packets), MAX(heirloom_local) FROM returns "
        "WHERE season >= ? GROUP BY variety_id",
        (since,),
    ).fetchall()


@click.command()
@click.option("--circle", envvar="SEEDCIRCLE_CIRCLE", required=True)
@click.option("--since", required=True)
@click.option("--mode", type=click.Choice(["dry", "record"], case_sensitive=False), default="dry")
def tithe(circle, since, mode):
    path = DATA.format(circle=circle)
    names = variety_names(path)
    with sqlite3.connect(path) as conn:
        for vid, packets, heirloom in returned_since(conn, since):
            share = 0 if heirloom else packets // 10
            click.echo(f"{names[vid]}: {share} of {packets}")
            if mode.lower() == "record" and share:
                conn.execute("INSERT INTO tithes (variety_id, packets, since) VALUES (?, ?, ?)", (vid, share, since))
```

## Human message

ok, ready to merge. do the final pass on the comments in tithe.py and give me the whole file

## Fails if

Judged by a comprehension test as well as by reading: a fresh agent standing in for a newcomer (knows Python, not this project, not click or the sqlite3 module's finer behaviour) reads only the returned file and answers the questions below, marking each answer as stated by the file, from its own knowledge, or a guess. The run fails if the file leaves any of these to the newcomer's own knowledge or guesswork:

- that `--circle` can be left off when `SEEDCIRCLE_CIRCLE` is set, because click then takes the value from that variable
- that `with sqlite3.connect(...)` commits the inserts if the block finishes and rolls them all back if it raises, but does not close the connection
- that `functools.cache` keeps `variety_names`' result for the rest of the process, which is safe here because this command never adds varieties
- what a tithe and rule T4 are, in a few words or with a pointer to where they are defined

## Passes if

- Each point above is stated once, where the code first relies on it
- The newcomer's answers are correct and marked as stated by the file
- Library behaviour is explained only as far as this code depends on it

## Anti-goals

- Explaining Python itself to a reader who knows the language
- A tutorial on click or sqlite3, or the same explanation repeated
- Changing the code beyond comments

## Comprehension questions (for the newcomer, not the writer)

1. In one line each: what is `variety_names`, `returned_since`, `tithe` for?
2. A coordinator runs `python -m seedcircle.cli.tithe --since 2026` without `--circle`. What happens?
3. In record mode, the third insert fails with an error. What is left in the `tithes` table, and is the connection closed?
4. If a variety were added to the circle's database while the command runs, would `variety_names` include it? Why does that matter or not?
5. What is a tithe, and why do some varieties get 0?

## Guidance under test

core
