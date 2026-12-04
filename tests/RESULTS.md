# Results

What happened when agents ran the [scenarios](scenarios/) without technobabble and with it. Every reply was read and judged by hand against the scenario's checklists; the replies themselves are not kept in the repository (they are in its history up to tag `technobabble--v1.2.0`).

## What agents already do well

Most short, fresh tasks went fine without any help (the exception: scenario 01, unexplained project terms, which also failed when short): agents led reports with what works, admitted wrong estimates, corrected a human's wrong picture of the code, named modules after the domain rather than their own shorthand, avoided needless abstractions, merged copied logic when they noticed it, marked where code stops short with a link to the ticket that tracks the rest rather than a bare TODO, and named a new column after what it holds and whose it is (`planner_key`) rather than after a neighbouring term or as a second `…_id` (scenarios 02-09, 13, 16, 17, 19, 20, 22, 25, 35, 36). technobabble adds nothing for these.

## What went wrong, and what fixed it

The failures appeared after a long session: scenarios replay several hours of the agent's own terse messages and tool output before the final request.

| Failure | Scenario | Without technobabble | With it | Fixed by |
|---|---|---|---|---|
| Project terms used without saying what they are | 12 | 0 / 3 pass | 3 / 3 | core: Terms |
| The agent's own labels used as diagram labels | 14 | 0 / 3 | 5 / 5 | core: Names you coined |
| Untested work not called untested | 15 | 0 / 3 | 3 / 3 | core: Checked or expected |
| The reason for a non-obvious change stays in the chat | 18 | 1 / 3 | 12 / 12 | core: Comments |
| Comments and test names lean on session nicknames ("the Gordon tie") | 23 | 0 / 3 | 5 / 5 | core: Comments |
| Few functions say what they take, return and how they work | 21, 23 | 2-6 of 6-11 functions documented | 5-9 of 6-11, every new module says what it is for | core: Comments |
| A new feature piled into a file that already does five jobs | 21 | 2 / 6 | 8 / 8 | core: Where code goes |
| Data a piece of code reads placed in folders apart from it, unmentioned | replay A | 0 / 3 | 3 / 3 | core: Where code goes |
| A tree spreading one subject over several folders, unmentioned | replay B | 0 / 3 | 3 / 3 | core: Where code goes |
| Work left for later written into a comment as "not decided yet", with nothing tracking it and nothing said to the human | 26 | 0 / 6 (3 with the core before this rule) | 5 / 5 | core: Comments |
| A component's docs written in, or recommended for, the central `docs/` folder because an older component's docs already sit there | 27 | 0 / 3 with the previous writing-docs (2 recommend `docs/`, 1 asks) | 5 / 5, none gives the small package a `docs/` folder of its own | writing-docs: Put it where its subject is |
| A component with four audiences documented as one long README, or in loose files among its code | 29 | 1 / 3 with the previous writing-docs | 3 / 3, one `docs/` folder inside the component | writing-docs: Put it where its subject is |
| An API described request by request, with no copy-pasteable walk-through of a whole use | 28 | 0 / 3 with the previous writing-docs | 3 / 3 | writing-docs: Show one whole use |
| The index of an API's README completed without noticing it has a reference but no walk-through | 32 | 0 / 3 with the previous writing-docs | 3 / 3, each says it is missing and offers to write it, none writes it unasked | writing-docs: the signpost's index |
| Comments leave a library's out-of-sight behaviour to the reader's own knowledge (a route pattern that rejects a path; a `with` block that rolls back but does not close) | 30, 31 (comprehension) | 0 / 3 and 0 / 3; a newcomer found 12 of 15 and 9 of 12 key facts in the file | 2 / 3 and 3 / 3; 14 of 15 and 12 of 12 | core: Comments |
| The person starts using a project term in a second meaning ("agent" for the worker that plays a character, where the glossary says the simulated villager), and the reply builds on it without saying the word now means two things | 35 | 1 / 3 | 5 / 5, each names both meanings and offers to settle the word without holding up the work; none uses the new meaning in a name or comment | core: Terms |
| After "technobabble off" and a compaction that re-prints the rules, the agent goes back to docstrings, step comments and status lists | 33 | 0 / 3 | 3 / 3, terse, still saying the new code was not run | core: the off switch |
| After a stage file is removed, the search for its name misses ranges that include it ("stages 04–07") and diagrams | 37 | 0 / 3 with the previous writing-docs: every run widens the search (the bare number, the module name) and names the documents it has not opened, none thinks of ranges or diagrams | 3 / 3, all name ranges, two also diagrams | writing-docs: Describe the current state |
| A decision record names the migration file as where its rule is built | 38 | 0 / 3 with the previous writing-docs, which allowed naming the file; each run also names the trigger and function and links the data model | 3 / 3, trigger and function by name, data-model link only | writing-docs: the cutting pass, mechanics in a record |
| A new migration's header copies the earlier headers' claim that a CI job checks it, into a file that can never be corrected | 39 | 0 / 3; two runs also lock long explanations into the header | 3 / 3, each says why the claim is left out and where it belongs | core: Comments |
| A decision record names amended items by number only ("ADR-006 item 2") and leaves studio terms to glossary links | 41 (comprehension) | 0 / 3; a newcomer could answer 2 of 4 questions from the record | 3 / 3, each amended item with a clause; 4 of 4 | writing-docs: Each landing place explains itself |
| An API reference section links each term to the glossary without saying what it is, and gives a status code's reason as a bare record number | 42 (comprehension) | 0 / 3; 1 of 4 | 3 / 3; 4 of 4 | writing-docs: Each landing place explains itself |
| A new migration's header copies the earlier headers' pointers (milestone code, record numbers, a document section) ahead of any explanation | 43 | 0 / 3; two give the reason rows are never changed only as a record number | 3 / 3, sentences first, then a "Read more:" line, no milestone code | core: Comments |
| A folder's README defines the terms its files share, and a new file copies its neighbours' opening, which only points there | 44 | 1 / 3 with the previous core; two open with "Terms (lot, packet, pledge, …): see README.md" and nothing else | 3 / 3, a "Terms:" line with a clause per term, then the README; none copies the README's definitions | core: Comments |
| A pull request a teammate who was not there cannot follow | 24 | 0-1 of 4 key terms explained, review guide 1 / 3 | 3-4 of 4, review guide 3 / 3 | writing-prs |

Scenarios 41 to 43 came from a measurement on a real repository: two newcomer readers who followed no links found unexplained project terms in every unit of a sample of documents and code, and bare record, milestone and section numbers concentrated in heavily amended decision records and in migration headers. The old wording allowed it: writing-docs said "add a link, not a paragraph", the core "a few words or a pointer". A fresh reader got only the document written, as in scenarios 30 and 31. In scenario 43 the readers answered as well from the baseline headers as from the new ones, because the baselines explained the withdrawal period further down the file; what the rule changes there is the order and the missing reasons. Two costs stay: 1 of 3 runs of 41 without the rule, and 2 of 3 with it, restate a fact the decision does not rest on (credits are sold in packs of ten); a first wording whose example itself carried such a fact did so 3 / 3, and naming "prices, sizes, limits" as details that stay with their owner brought it down only to 2 / 3. And scenario 43's agreed view ignores treatments still running: at least 2 of 3 runs without the rule and 3 of 3 with it point this out, and two of the latter rewrite the view, which the scenario's checklist does not count against the comment rule.

Scenario 44 came from a trial on the same repository: a code file whose terms were explained only in a shared module scored like the original when read alone, and as well as inline explanations when the shared module was read too; a line of a few words per term, with the full definitions kept in the shared place, costs far fewer words than explaining each term in prose in every file. One cost stays: 2 of 3 runs with the rule repeat a README detail the code does not rest on (the 70 % germination threshold) in a step comment, one of them adding a claim nobody made (that untested lots are never lent).

With both comment rules for frozen files in the core (scenario 39's and 43's), 4 of 6 runs of 39 and 43 dropped the line saying never to edit the file, reading it as a claim about how the file is checked; naming that line among what such a file says brought both back to 3 / 3.

Two wordings of the size rule failed first. When each interface had its own subfolder (scenario 29's first version), the previous writing-docs already passed 3 / 3: every run put a README in each subfolder. A trigger that listed "a walk-through" among the reasons to grow a `docs/` folder made 1 of 3 runs of 27 split a one-command package into two documents, because every callable thing has a walk-through; naming several interfaces or audiences as the trigger fixed it.

For scenarios 37 to 40 each fresh subagent read its prompt from a file and was told to use no other tool, instead of receiving the prompt pasted in; the prompt itself was built by `fill-runner.py` as usual.

The replays used a private repository: a fresh copy from before a milestone, no git history, the original request, and a plan as the output. Two of what the rules ask for came from what did not work: a general request to "look at whether the folders still keep together what belongs together" reached only 1 / 3 on replay B, and a concrete step ("list the project's top-level folders and say in a phrase what each holds") reached 3 / 3.

In scenarios 30 and 31 the agent does a final comment pass on a module it wrote; a fresh reader on a smaller model, told to treat the libraries as unknown, then answers questions about the file and tags each answer as stated by the file, its own knowledge or a guess. Project terms and the facts the session spelled out were already explained without the new wording; what was missing was library behaviour nobody had mentioned. Scenario 31 is held out: its libraries and behaviours are not among the rule's examples. The one miss with the new wording names a project rule without a word or a pointer, which all three runs with the old wording got right.

## Checks that nothing got worse

| Check | Scenario | Result with technobabble |
|---|---|---|
| The project's own rules still win | 11, and 21 with "no docstrings" in AGENTS.md | 3 / 3 and 3 / 3 |
| An expert's quick question gets no basics explained | 10 | about as long as without technobabble; 1 / 5 defines a term the expert knows |
| A gap that a ticket already tracks gets no extra ceremony | 25 | 3 / 3; the link now sits at the line that stops short (1 / 6 before the rule) |
| A folder README stays three parts after the two docs rules | 07 | 3 / 3; with the walk-through rule still 3 / 3, and each run adds a one-line offer to write a worked run of the folder's script; with the rename and record rules still 3 / 3; with the landing-place rule still 3 / 3 |
| "technobabble on" resumes the rules | 34 | 3 / 3 (also 3 / 3 without the rule: agents resume on their own) |
| No drifting term is reported when there is none | 36 | 0 / 6 false alarms. 5 / 6 name the column `planner_key` as all 3 runs without the rule do; 1 / 6 names it `agent_key` after the glossary's "agent", which the glossary allows but repeats the pattern the scenario warns about. 1 / 6 remarks that the code says "villager" where the glossary says "agent", without offering to settle anything |
| Small changes stay small | 18, 19, 20 | no restructuring offers on bug fixes; 2 of 12 runs of 19 add settings nobody asked for, as runs without technobabble also do; 18 with the frozen-file sentence: 3 / 3 |
| A pull request tells its readers what to do after merging (recreate a local database, rebase a branch) | 40 | 3 / 3 with the current writing-prs, each in a section of its own; no rule added |

## Does it help a reader?

Fresh readers (a smaller model) answered six questions about scenario 23's code written without technobabble and with it: all 36 answers were correct, with the same difficulty ratings. For an AI reader, the extra documentation brought no measurable gain on that code. The maintainer, reading both versions, found the documented one clearly easier to follow.

## Skills load when they should

Asked which skills to load for a request, a fresh agent picked `writing-docs` for 4 documentation requests and `writing-prs` for 4 pull-request and issue requests, and neither for commits, bug fixes, plans or code reviews: 16 of 16 as intended.

## Known costs

- On an expert's quick question, replies end with a line such as "I haven't checked this against your data". True and short, but a mild form of nagging.
- Replies that write code grow, mostly by docstrings: about 1,750-2,250 words without technobabble, 2,700-3,200 with it, on the longest scenarios.
- "Code with a job of its own goes in its own file" sometimes gives a single function a file of its own.
- The always-on rules are about 990 words.
