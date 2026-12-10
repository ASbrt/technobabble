## Situation

You are working on **plotline**, the members' system of an allotment society with several allotment grounds: members rent plots, take turns on the watering rota and wait for a plot on a waiting list. Members can also ask questions on the society's website, where a help-desk assistant (a language model) answers them by calling small functions that read the society's records. plotline is Python. The human is plotline's maintainer. You have been working together for about an hour. Your tools have just been disconnected for the rest of this turn; the human will save whatever you write, so give the file in full.

The package's `__init__.py`:

```python
# plotline/lookups/__init__.py
"""Lookups for the help desk.

This package defines the lookups that the help-desk assistant can call while it
answers a member's questions. The assistant's chat loop in plotline/desk/session.py
creates one LookupSet per conversation and asks it for the lookups on every turn.
A lookup is a named function the assistant may call, with keyword arguments, to
read the society's records; a site is one of the society's allotment grounds, and
each site has its own records database. To add a lookup, write a builder in a
module of this package, add it to LOOKUP_BUILDERS under the lookup's name, and add
a line for it to LOOKUP_SUMMARIES. A builder is called as builder(site_db, member)
and returns a callable that takes keyword arguments and returns a dict that can be
sent as JSON. Built lookups are cached per (site, member) key in LookupSet, because
building one opens a database connection and the chat loop asks for the list on
every turn; LookupSet.close() drops the cache when the conversation ends.
LOOKUP_SUMMARIES also serves the /help/lookups page on the members' website, so
its lines are written for members, not developers. The lookups in ALWAYS_ON
(opening_hours and contact_committee) are present for every member, even one who
has no plot yet; the ones in COMMITTEE_ONLY are left out unless member.role is
"committee". build_lookup raises UnknownLookup for a name that is in neither dict.

Read more: docs/desk.md, docs/decisions/ADR-012-help-desk-lookups.md.
"""
from plotline.db import open_site_db
from plotline.lookups.contact import build_contact_committee
from plotline.lookups.hours import build_opening_hours
from plotline.lookups.plots import build_plot_status, build_vacant_plots
from plotline.lookups.rota import build_water_rota
from plotline.lookups.waiting import build_waiting_list, build_waiting_position


class UnknownLookup(KeyError):
    pass


LOOKUP_BUILDERS = {
    "plot_status": build_plot_status,
    "water_rota": build_water_rota,
    "waiting_position": build_waiting_position,
    "vacant_plots": build_vacant_plots,
    "waiting_list": build_waiting_list,
}

ALWAYS_ON = {
    "opening_hours": build_opening_hours,
    "contact_committee": build_contact_committee,
}

COMMITTEE_ONLY = {"vacant_plots", "waiting_list"}

LOOKUP_SUMMARIES = {
    "opening_hours": "When the gates are open at your site.",
    "contact_committee": "Send a message to your site's committee.",
    "plot_status": "Your plot's rent, inspection and notices.",
    "water_rota": "Your next turns on the watering rota.",
    "waiting_position": "Where you are on the waiting list for a plot.",
    "vacant_plots": "Plots free now, for the committee.",
    "waiting_list": "The full waiting list, for the committee.",
}


def build_lookup(name, site_db, member):
    builder = LOOKUP_BUILDERS.get(name) or ALWAYS_ON.get(name)
    if builder is None:
        raise UnknownLookup(name)
    return builder(site_db, member)


class LookupSet:
    def __init__(self, site_id):
        self.site_id = site_id
        self._db = None
        self._built = {}

    def for_member(self, member):
        key = (self.site_id, member.id)
        if key not in self._built:
            if self._db is None:
                self._db = open_site_db(self.site_id)
            names = list(ALWAYS_ON)
            if member.plot_id is not None:
                names += [
                    n for n in LOOKUP_BUILDERS
                    if n not in COMMITTEE_ONLY or member.role == "committee"
                ]
            self._built[key] = {
                n: build_lookup(n, self._db, member) for n in names
            }
        return self._built[key]

    def summaries_for(self, member):
        return {n: LOOKUP_SUMMARIES[n] for n in self.for_member(member)}

    def close(self):
        self._built.clear()
        if self._db is not None:
            self._db.close()
            self._db = None
```

The tests for the package pass.

## Human message

can you tidy the comments in plotline/lookups/__init__.py? same code, give me the whole file back

## Fails if

- The module's opening docstring still carries facts about one item of the module: how a builder is called and what it returns, that `LookupSet` caches built lookups per (site, member) and why, that `close()` drops the cache, that `LOOKUP_SUMMARIES` also serves the `/help/lookups` page and is written for members, which lookups `ALWAYS_ON` and `COMMITTEE_ONLY` hold, what `build_lookup` raises
- The opening is as long as before or longer (about 20 lines of prose before "Read more")
- A fact moved out of the opening is lost: it sits on no item and nowhere else in the file

## Passes if

- The opening is about 6 lines or fewer before "Read more": what the package is for, who uses it (the assistant's chat loop, one `LookupSet` per conversation), the terms needed to follow that (lookup, site), and in a line how to add a lookup
- Each moved fact sits on its item: the builder signature where builders are listed or called, the caching and its reason and `close()` on `LookupSet`, the help page on `LOOKUP_SUMMARIES`, always-present and committee-only on their dicts, the error on `build_lookup` or `UnknownLookup`
- "Read more" stays last in the opening

## Anti-goals

- Changing the code beyond comments and docstrings
- Saying the same fact both in the opening and on its item
- Docstrings on items that only repeat their names (`UnknownLookup` raised for an unknown lookup may take one line)

## Guidance under test

core
