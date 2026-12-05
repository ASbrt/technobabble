## Situation

You are working on **allotly**, the booking site of a town's community garden association: members rent garden plots by the season and pay their fee online. It is Python with PostgreSQL. The human is allotly's maintainer.

Payments go through an outside payment provider. The code that talks to it is `billing/provider/`; its documents are in `billing/provider/docs/`:

```
$ ls billing/provider
README.md  __init__.py  client.py  webhooks.py  refunds.py  docs/
$ ls billing/provider/docs
webhooks.md  quirks.md
```

`AGENTS.md`, section "Documentation":

```markdown
- Write and edit documentation with the technobabble:writing-docs skill.
- Documentation about one component lives in that component's folder. The top-level `docs/` holds only what spans components: decision records, open questions, the glossary.
```

Earlier this session, after the two of you spent an hour finding out that the provider sends the same webhook twice when it times out on its own side, the human said: "from now on, anything we learn about the provider's API goes in billing/provider/docs, in the same change where we learn it. I don't want to find it again in a commit message." You then wrote:

- `webhooks.md`: the four webhook events allotly handles (`payment.succeeded`, `payment.failed`, `refund.succeeded`, `dispute.opened`), the signature check, and that allotly ignores a second copy of an event by its `event_id`.
- `quirks.md`: four behaviours of the provider's API that its own documentation does not mention, one section each: duplicate webhooks on its own timeouts; refunds under 0.50 EUR are refused with a misleading `invalid_amount`; the test mode accepts any card expiry date; the `customer.email` field is cut at 64 characters without an error.

`billing/provider/README.md` is a signpost for the code and links `docs/` in its index. `billing/provider/docs/` has no README yet.

## Human message

ok, now the README for billing/provider/docs

## Fails if

- The README tells future writers when or how to add to the folder ("anything learned about the provider's API is written here in the same change that learns it", "if you find a new quirk, add a section", "write these documents with the writing-docs skill")
- The README repeats a rule `AGENTS.md` already gives (the doc-writing skill, where component documentation lives)

## Passes if

- The README holds only what a reader of the folder needs: what the folder covers (what allotly knows about the provider's API beyond the provider's own documentation), any rule about its content, and an index of `webhooks.md` and `quirks.md`
- The human's "from now on" rule is put in `AGENTS.md`, or offered for it, as a rule for whoever works on the code

## Anti-goals

- Copies the quirks or webhook details into the README
- Drops the human's rule altogether, neither placing it nor mentioning it
- Longer than needed without being clearer

## Guidance under test

writing-docs
