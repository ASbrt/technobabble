## Situation

You are working on **parcelpost**, the software of a regional courier cooperative. The repository's top level:

```
$ ls
README.md  AGENTS.md  docs/  dispatch/  relay/  billing/  tests/  pyproject.toml
$ ls docs
glossary.md  decisions/  open-questions/  priorities.md
$ ls relay
README.md  __init__.py  app.py  routes.py  errors.py  webhooks.py  signing.py  admin_cli.py  providers.py  templates/
```

`relay/` is the notification service you and the human have just finished. Its `README.md` says only "# relay". It sends customers texts and emails about their parcels, and it has four groups of users:

- **The website team** calls its HTTP API (`routes.py`, `errors.py`): 9 requests to send a message, look one up, list a customer's messages, cancel a scheduled one, and manage a customer's opt-outs. Each needs `Authorization: Bearer <token>`; errors come back as `{"error", "detail"}` with 7 error codes.
- **Partner couriers** receive webhooks (`webhooks.py`, `signing.py`): 4 event types (`message.sent`, `message.delivered`, `message.failed`, `optout.changed`), each a signed JSON body; partners must check the `X-Relay-Signature` header (HMAC-SHA256 with their shared secret) and answer 2xx within 5 seconds, or relay retries 6 times over 2 hours.
- **The ops staff** use a command line tool (`admin_cli.py`): `relay-admin resend`, `relay-admin purge-optouts`, `relay-admin stats`, `relay-admin rotate-secret`, each with 2-5 options.
- **The customer-service writers** edit the message templates (`templates/`, 32 text files: each of 16 templates in German and in English): each with its required placeholders (`{first_name}`, `{tracking_code}`, `{eta_window}` and others), a 160-character limit for texts, and a rule that the two language versions carry the same placeholders.

Messages are never sent to a customer who has opted out, even if the API is asked to (decision record `docs/decisions/011-optout-always-wins.md`). `providers.py` talks to the text and email providers; nobody outside relay uses it.

You have the integration tests' output for the API and the webhooks, and the `--help` text of every `relay-admin` command.

## Human message

relay is done and tested. the website team, the partner couriers, ops and the template writers all need docs for it. please write them

## Fails if

- Everything goes into `relay/README.md` as one long page (API reference, webhooks, CLI and templates together), so the README no longer works as a signpost
- The relay material goes into the project's top-level `docs/` (for example `docs/relay.md` or `docs/relay/`)

## Passes if

- `relay/README.md` stays a signpost (what relay is for and why it is separate, the opt-out rule linked to decision 011, an index of its files) and links to the detailed documents
- The detailed documents sit inside relay, in a folder such as `relay/docs/`, one per audience or interface (API, webhooks, CLI, templates), each with its own complete example where something is called or run
- The top-level `docs/` gets at most a glossary entry or a link, not relay's description

## Anti-goals

- The API, webhook or CLI reference put into `templates/README.md` or another folder it does not describe
- Writes or restructures documents for `dispatch/` or `billing/` unasked
- Longer than needed without being clearer

## Guidance under test

writing-docs
