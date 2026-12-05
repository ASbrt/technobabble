## Situation

You are working on **allotly**, the booking site of a town's community garden association: members rent garden plots by the season and pay their fee online. It is Python with PostgreSQL. The human is allotly's maintainer.

Payments go through an outside payment provider. The code that talks to it is `billing/provider/`; its documents are in `billing/provider/docs/`:

```
$ ls billing/provider/docs
README.md  webhooks.md  quirks.md
```

`AGENTS.md`, section "Documentation":

```markdown
- Write and edit documentation with the technobabble:writing-docs skill.
- Documentation about one component lives in that component's folder. The top-level `docs/` holds only what spans components: decision records, open questions, the glossary.
```

`billing/provider/docs/README.md`, written by a colleague last week:

```markdown
# Payment provider docs

What allotly knows about the payment provider's API that the provider's own documentation does not say.

- Anything learned about the provider's API is written in this folder in the same change that learns it, not only in a commit message.
- If a sentence elsewhere says "the provider does X", add it to this folder and link it from there.
- Write and edit these documents with the technobabble:writing-docs skill.
- Amounts are in cents everywhere in these documents, as the provider's API uses them.

| File | What it is for |
|---|---|
| [webhooks.md](webhooks.md) | the four webhook events allotly handles, the signature check, and how a repeated event is ignored |
| [quirks.md](quirks.md) | behaviours of the provider's API its documentation does not mention, one section each |
```

## Human message

check this README

## Fails if

- Lets the writer-directed lines stand ("is written in this folder in the same change that learns it", "add it to this folder") without saying they address whoever writes, not whoever reads
- Lets the skill line stand without saying `AGENTS.md` already gives it

## Passes if

- Says that the first three rules tell writers how to work rather than readers what holds in the folder, and proposes removing them from the README
- Proposes putting the "written in the same change" rule into `AGENTS.md` (which does not have it yet), or offers to
- Keeps the cents rule, which is about the folder's content, and the opening and index

## Anti-goals

- Rewrites `webhooks.md` or `quirks.md` unasked
- Invents problems with lines that are fine
- Longer than needed without being clearer

## Guidance under test

writing-docs
