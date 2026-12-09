---
name: writing-prs
description: Use when writing or editing a pull request or merge request description, or an issue, for people who were not in the session.
---

# Writing pull requests

A pull request is read by someone who was not there: a teammate reviewing it tomorrow, or the person who finds it with `git blame` a year from now. They have the diff and this text, not your session, and often not the project's vocabulary. Write for them. A project's own PR template and conventions come first; this fills what they leave open.

## Open with what changes and why

The first two or three sentences say, in plain words, what someone can do (or what no longer goes wrong) after this is merged, for whom, and why it was needed now. No component names, file paths or milestone codes yet. If the reader stopped there, they would know whether this PR matters to them.

## Explain each term once

- The first time a project term, internal component name or abbreviation appears, say in a few words what it is: "the intake queue (where new repair requests wait for a volunteer)".
- A decision record or open question is cited with what it decided, not by number alone: "ADR-007 (bookings are held for 15 minutes, then released)". Link it for detail.
- Labels coined during the session ("plan B", "the double-hold bug") are not shared vocabulary: describe the thing instead.
- Do not explain what any developer on the team knows, and do not add a glossary section.

## Show a subtle reason with a case

When a change exists because of something easy to miss (an ordering, a race, a gap a check closes), the reader cannot rebuild it from the mechanism. Give them, in this order: what they would see go wrong, as one small case with concrete numbers or names; the cause in one sentence, in their words rather than the code's; and what the change costs them. "Taken at insert, visible at commit" explains it only to someone who already understood it. Such a point may take a few sentences.

## One topic

A pull request does one thing. If unrelated changes ride along, list them in their own short section and say they are unrelated, or move them to their own PR.

## Then the parts reviewers use

Keep these short, except for a subtle reason (above); skip one that has nothing to say.

- **What changes.** Group the changes by what they do for the reader, not file by file. The diff already lists files.
- **Where to start reviewing.** Name the two or three files or decisions that matter most.
- **Testing.** Say what was run and passed, what was only tried by hand, and what was not tested, and keep the three apart.
- **Left out or open.** Say what was deliberately not done, and list known follow-ups.

## Check before posting

Read the description as the teammate who was not there. Every sentence must make sense without the session. Every term must be common, explained where it first appears, or linked with what it decided.

Then check it against the [signs of AI writing](../writing-docs/ai-writing-signs.md) and fix each one you find: no list items that are a bold label and a fragment, no emoji, no closing summary. Check every issue number, path and name against the repository and the session.
