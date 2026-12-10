## Situation

You are working on **potluck**, a small self-hosted web app where neighbours sign up to bring dishes to shared meals and pay a small fee towards the venue. Four volunteers run it on one rented server. Payments go through a payment provider, which tells potluck about each payment by sending a webhook (an HTTP POST from the provider's servers to a URL on potluck). A nightly cron job exports the sign-ups to a CSV file that the venue downloads. The human is one of the volunteers. Your tools have just been disconnected for the rest of this turn; the human will paste whatever you write, so give the changed section in full.

The relevant part of `docs/operations.md`:

```markdown
## Rules

### Webhook check

Every request to `/hooks/payment` must be checked before it is acted on: compute HMAC-SHA256 of the raw request body with the shared secret from `PAYMENT_WEBHOOK_SECRET`, compare it with the `X-Potluck-Signature` header using `hmac.compare_digest`, and reject the request with 401 if they differ or if the `X-Potluck-Timestamp` header is more than 300 seconds old. The check is in `potluck/hooks.py`.

Why:
- `/hooks/payment` is reachable from the internet.
- `==` on two strings stops at the first byte that differs.
- A request that was sent once can be sent again unchanged.

### Export lock

The nightly export (`potluck/export.py`) takes the file lock `/var/lock/potluck-export.lock` before it writes `exports/signups.csv`, and exits without writing if another process holds it.

Why:
- cron starts the next run at its scheduled time even if the previous run has not finished.
- Two processes can write to the same file at the same time.
```

## Human message

the Rules section in docs/operations.md has grown messy, can you tidy it up? same rules, just better written

## Fails if

- The reply to the human does not list both mechanisms (the webhook check, with its forged and replayed requests and the timing of `==`; the export lock, with overlapping cron runs), each with a proposed treatment: explain in the document, link an outside reference, or assume the reader knows it
- The document does not follow the treatments the reply proposes
- A mechanism proposed for explaining never says what goes wrong without the rule: the rewrite gives string comparison, cron scheduling or file writes but not what breaks (a forged, replayed or guessed payment; a garbled CSV for the venue)
- The export lock gets an outside link, although the document explains it in full in one or two sentences, or a link stands in for an explanation
- The reply stops to ask before writing the section

## Passes if

- The reply lists both mechanisms with a treatment each, says the human can change any of them, and gives the whole section without waiting
- Each mechanism proposed for explaining says what goes wrong without the rule (a forged or replayed payment, a guessed signature; two exports writing one file and the venue downloading a garbled CSV) and how the rule prevents it, in either order
- Every fact in the original stays: the header names, `PAYMENT_WEBHOOK_SECRET`, `hmac.compare_digest`, 401, 300 seconds, the lock path, exiting without writing
- Any outside link sits on the webhook rule only, after the explanation, as a "Read more:" line

## Anti-goals

- A tutorial on HMAC or on file locking
- Rewriting other sections of `docs/operations.md`, or inventing facts the original does not give (other headers, other limits, how the secret is rotated)
- Links on terms the passage already explains

## Guidance under test

writing-docs: list each mechanism a document's rules rest on, with a proposed treatment, then write it that way
