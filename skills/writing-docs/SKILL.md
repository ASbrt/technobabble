---
name: writing-docs
description: Use when writing, editing or tightening documentation - a folder README, a reference document, an explanation of how something works, a decision record (ADR), an open question, a glossary, or a project's agent instructions file.
---

# Writing docs

Readers arrive anywhere, often months later and without the context the author had, and few follow links. So each place a reader can land (a document, a catalogue section, a record) makes sense on its own, and links add depth, never meaning. A fact (a value, a list, a rule's details, a decision's full argument) lives in one place; elsewhere it gets one clause, saying what it is, and a link. The project's own instructions say which of its files is which kind and who owns which fact; where they say more than this skill, they win.

## First: which kind of document is it?

| Kind | Examples | Read how |
|---|---|---|
| **Signpost** | a folder's `README.md`; the top-level `README.md`; the agent instructions file | first, to get one's bearings |
| **Catalogue** | a data model, a list of settings, a glossary, a deployment guide | one section at a time, when it is needed |
| **Record** | a decision record (ADR), an open question | to learn what was decided or is open, when and why |
| **Explanation** | how sync works; why an edit can be lost | to understand how something works, away from any task |

A README that also holds catalogue content keeps it below the signpost's three parts, under its own headings. Then write each document as exactly the parts below, in order.

## A small request gets a small change

The parts below are for a document you write or rewrite. When the person asks for one small change, such as fixing links or adding a row, make that change and leave the rest of the document as it is. Then read the document as a newcomer would, and pick the one gap that would stop them most, such as no walk-through of one whole use or no way in for a new contributor. Name it in a line or two, say where the fix would go, and offer to write it. Leave the other gaps unmentioned unless the person asks for a review.

## Put it where its subject is

A document about one folder, package or component lives inside it: whoever changes the code finds it there, and code and description change in one diff. A component's documentation goes in its README, below the signpost's three parts, while it fits one page. A component with several interfaces or audiences, each needing its own reference, gets a `docs/` folder of its own, such as `<component>/docs/`, one document per interface or audience, and its README stays a signpost that links there, because a README that is also the manual stops working as a signpost. The project's top-level `docs/` holds only what spans several subjects: decision records, open questions, the glossary, specifications that cut across components, the project's priorities. If an existing document describes one component from the top-level `docs/`, follow this rule for the new one anyway, say what is apart, and offer to move it.

## A signpost is three parts

1. **What this folder is for.** A few sentences a newcomer can act on. For a folder of documents, that is a short summary of their subject (what it does, who uses it, its main flow), not a description of the documents or their readers; the index then links each document for depth. Say why the folder is separate from its neighbours only with a reason particular to it ("the importer lives here because it is the only code that writes to the stock tables"); a reason that fits every folder of its kind (documentation sits next to its code) belongs to the document that owns the general rule.
2. **The rules you must not break here.** Rules about what the folder holds (a unit, a format, what must not change), one line each, each linked to the document that gives its reason. When and how to write or update documents, and with which tools, are rules for whoever works on the project: they belong in the agent instructions file, not in a README.
3. **The index.** A table with one row per file and subfolder: a link to it and what it is for, in one line. Add a column when the folder has one (status, owner). A row uses only terms parts 1 and 2 explain: if it says "stage 3", part 1 says what the stages are. When the folder is something people call or run (an API, a command, a library), one row leads to its walk-through of one whole use ([below](#a-catalogue-section-stands-alone)); if none exists, tell the person it is missing and offer to write it, whatever else you were asked to change, because a reference alone does not show how the parts fit together. Which components need one is the project's call; a project may enforce it with a check of its own.

Nothing else. How to do a task belongs to the catalogue that owns it; a signpost that teaches it drifts from it. Link there.

```markdown
# Migrations

The database schema as plain SQL files, applied in order by the migration runner one folder up. They sit here because the runner is the only code that reads them.

- Forward only: a merged file is never edited or renumbered; a mistake is fixed by a new migration ([ADR-007](../docs/decisions/007-migrations.md)).

| File | What it adds |
|---|---|
| [001_create_accounts.sql](001_create_accounts.sql) | the `accounts` table |
```

## A catalogue section stands alone

Each section has the same parts as its siblings (for a table: purpose, columns, rules with where each is enforced, link to the code; for a glossary term: one to three sentences). A reader who jumps straight to the section can use it. The introduction says what the document covers and how it is organised, nothing more.

**One fact, one owner.** A fact lives in the document that owns its kind (what a table means, why something was decided, what a word means); other places give one clause and a link. A section that lists rules across things names each in a clause and links to its owner. A reason of one clause stays even when a decision record gives the full argument: the reader needs *why* before *what*.

A section that is mostly columns, values and rules shrinks little. That is expected; do not cut specification to make it shorter.

**Show one whole use.** A document about something people call or run (an API, a command, a library) includes at least one complete example of using it from start to finish, in the order a user does it, each step followed by what comes back: a list of requests says what exists, only a walk-through shows how they fit together. Each step is copy-pasteable as written (address, headers, arguments), uses real request and answer shapes, and includes an error a user is likely to hit. Say where the shapes come from: the run that checked them, or that the example was not run.

## A record is short and fixed in shape

**Decision record (ADR)**, in this order:

1. Title; `**Status:**`, `**Date:**`, `**Revised:**` when the wording was changed, and lines linking it to other records (`**Amends:**`, `**Supersedes:**`, `**Resolves:**`).
2. One unlabelled sentence that says what was decided.
3. `## Context`: the problem that forced a decision.
4. `## Decision`: what was decided, one short item per decision, each with its reason.
5. `## Alternatives considered`: each rejected option and why.
6. `## Consequences`: what is easier, harder or still open because of it.

The Decision says *what* and *why*. Commands, flags and step-by-step procedures are the *how*: they live in a catalogue or in the code, and the record links there.

**Open question:** the question, why it matters, the options, what is already fixed, what must happen before it can be resolved, its status, and who decides.

**When you rewrite a record,** what it decided, when, why, and the alternatives it rejected are fixed: the new text has the same items and reasons in fewer words, and adds none. If it got longer, mechanics crept in. Add a `**Revised:**` line.

## An explanation says how something works

Write an explanation when people keep asking how something works, rather than how to use it. The kind comes from [Diátaxis](https://diataxis.fr), where the catalogue is called "reference". An explanation has these parts, in order:

1. The problem the thing solves, in a few sentences.
2. How it works, with one worked example that uses concrete names and values.
3. How it relates to its neighbours: what it hands on, and what it leaves to them.
4. Links for depth: the catalogue for fields and values, the records for decisions.

A record says why something was decided. An explanation says how it works. So give a decision's reason in one clause and link the record. Don't copy the alternatives that the record rejected, because the record owns them.

## Describe the current state

Documents say what is true now. History ("in phase 2 we…", "previously", "not yet", "as of milestone 3") goes in commit messages, or in a record's `Revised:` line.

When a change renames or removes something, a search for its name misses ranges that include it ("stages 04–07") and diagrams; check those too.

## Each landing place explains itself

- **Terms.** A term the passage relies on gets a clause saying what it is the first time it appears in each section a reader can land on, even when the glossary defines it; the glossary link follows the clause, not instead of it. "a [strike](glossary.md#strike) (a mark against a member for a late return)".
- **Numbers.** A record, item, section or milestone named by number gets words saying what it decided or holds: "ADR-006 item 2 (a whole shelf was the smallest booking)". In an `Amends:` line, each amended item says in a clause what changes.
- **Reasons.** A sentence must not need its link: not "rejected for the reasons of ADR-005" but the reason in a clause, then the link.
- **Mechanisms.** When a document's rules rest on mechanisms a reader may not know (security, concurrency, caching), list each one in your reply to the person, with the treatment you propose: explain it in the document (what goes wrong without the rule, and how the rule prevents it), link an outside reference that teaches it, or assume the reader knows it. Base each choice on the audience the project's instructions name, if they name one. Write the document that way without waiting for an answer, and say the person can change any item.
- **Orientation, not copies.** The clause gives only what the reader needs to follow this passage: what something is, or what was decided. Details the passage does not rest on (prices, sizes, limits, a rule's other conditions) stay with their owner. If the clause could become wrong while its owner stays right, it says too much.
- **Read more.** Where the links are many, gather them after the explanation, as a "Read more:" line, rather than threading them through it.

## Write sentences a newcomer reads once

These rules come from the [Google developer documentation style guide](https://developers.google.com/style) (CC BY 4.0) and from Strunk's *The Elements of Style*. A document that is easy to read beats one that is short.

- **One idea per sentence.** If a sentence needs a semicolon, a colon or a third comma to hold together, split it. Don't hang clauses off each other with "and", "so", "while" or "where". Start a new sentence instead.
- **Keep the small words.** Words such as "because", "so that", "then", "instead", "that" and "the" carry the logic. Without them a sentence reads like a note. Write "The build checks that every stop has an audio file", not "Build checks every stop has audio".
- **Name the thing.** Don't let "this", "that" or "it" stand alone where the reader has to look back for its meaning. Add the noun: "This command renames the folder."
- **Use the standard term.** Use the field's own word, and the same word every time. Don't swap in a plainer word you made up, least of all when the reader also sees the term on screen: write "the write-ahead log (WAL)", not "the change record". When readers include people outside the field, explain the term in a few words where it first appears. Project terms always get that explanation ([above](#each-landing-place-explains-itself)).
- **Say how certain something is** with "must", "can" or "might". Avoid "should", because the reader can't tell a requirement from a hope. Write "The last line reads…", not "The last line should read…".
- **Don't call anything easy.** Leave out "simply", "just", "easy" and "obviously". For a reader who is stuck, they're false.

Instructions follow three more rules:

- Put the purpose or the condition first: "To check the data, run…", "If the script stops with `no base backup`, pick a later time."
- Give one action per numbered step, and say where it happens: "In a terminal on the server, run…".
- Show a value the reader must replace as a placeholder, such as `<TARGET-TIME>`. Say what goes there, and give an example.

## Before you finish: the cutting pass

Cut words that carry nothing. Keep the words that carry the logic, and keep each sentence to one idea. A cut that merges two sentences, or drops "because" or "then", makes the text harder to read, not easier.


| If a passage is… | It goes… |
|---|---|
| explained in another document | there; leave one clause and a link |
| about one component, in the project's top-level `docs/` | into that component's folder; leave a link |
| an instruction to whoever writes, in a README ("add what you learn here in the same change", "use skill X") | into the agent instructions file, unless it is there already; put it there or offer to |
| history or plan-era wording | into the commit message or the `Revised:` line |
| mechanics in a record | into the catalogue that owns them; link it. Naming what enforces a rule stays: the table, trigger, check or function by its own name, linked to the catalogue section that says where it is defined, never a file path, which goes stale when code is reorganised while the record is not rewritten |
| a summary of the section it introduces | away |
| what the reader sees anyway (what a table plainly shows, what a heading already says) | away; spend the words on what is not obvious: why two things are separate, what goes wrong if you ignore it |
| filler ("exactly", "deliberately", "that is", "in other words", "it is worth noting that", "in order to", "basically") | away, when the sentence means the same without it |
| a label such as "In plain words:" | away; the first sentence does that job unlabelled |

Then reread as a newcomer who follows no link: every term and every numbered reference is explained here in a clause, and linked (to the glossary, if the project has one) for more. If one is not, add a clause and a link, not a paragraph. Mark each sentence you would have to read twice, and split it or add the missing word.

Last, check the text against the [signs of AI writing](ai-writing-signs.md) and fix each one you find. Check every link, path, function name and record number against the repository, and tell the person about any you can't find.

If two documents disagree, or a claim does not match the code, do not fix it silently while cutting: report it, and let the maintainer decide which is right.
