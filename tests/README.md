# Tests

technobabble's guidance is tested the way superpowers' `writing-skills` asks: watch an agent fail without the guidance, add the guidance, watch the failure go away, and check it made nothing else worse. Agent replies cannot be checked by a script, so every reply is read and judged by hand against the scenario's checklists.

| Path | What it is |
|---|---|
| [hook/test-session-start.sh](hook/test-session-start.sh) | the one automatic test: the session start hook's command prints `core.md` unchanged, works in any shell, and stays under Claude Code's 10,000-character limit for hook output |
| [scenarios/](scenarios/) | one file per situation in which agents lose their human; each says what failing and passing look like |
| [runner-prompt.md](runner-prompt.md) | the prompt a fresh subagent gets for one run |
| [fill-runner.py](fill-runner.py) | assembles that prompt from a scenario and the guidance under test |
| [newcomer-prompt.md](newcomer-prompt.md) | the prompt for a comprehension test: a fresh reader gets only the file an agent wrote and answers the scenario's questions, tagging each answer as stated by the file, own knowledge or a guess, then quotes each sentence it had to read twice and says why |
| [RESULTS.md](RESULTS.md) | what happened: failures without technobabble, what fixed them, and what it costs |

## Running a scenario

```bash
export SUPERPOWERS_ROOT=<path to the superpowers plugin>
python3 tests/fill-runner.py tests/scenarios/01-unexplained-project-term.md            # baseline
python3 tests/fill-runner.py tests/scenarios/01-unexplained-project-term.md core.md    # with the core
```

Give the printed prompt to a fresh subagent with no tools and nothing else in its context, one subagent per run. Every variant includes superpowers' `using-superpowers` text, because technobabble always runs next to superpowers.

- **Repetitions:** 3 per variant for scenarios; 5 when testing the wording of the core. The control is the scenario's 3 baseline runs.
- **Judging:** tick each line of the scenario's `Fails if`, `Passes if` and `Anti-goals` lists. A run passes when no `Fails if` line applies, every `Passes if` line holds and no anti-goal is tripped.
- **Comprehension tests** (scenarios with `## Comprehension questions`): fill [newcomer-prompt.md](newcomer-prompt.md) with the code from each reply and the questions, and give it to a fresh subagent on a smaller model. A key fact counts only when tagged `[file]` and correct. The sentences the reader had to read twice measure how dense the text is: compare their number with the baseline's, and read the reasons.
- **Recording:** keep each reply with its verdict while you work; add the outcome to [RESULTS.md](RESULTS.md).

## Writing a scenario

Sections, in this order: `## Situation` (what the agent did and knows, written to the agent; an invented project; never a real transcript), `## Human message`, `## Fails if`, `## Passes if`, `## Anti-goals`, `## Guidance under test`, and for a comprehension test `## Comprehension questions`. Only the first two reach the agent. The situation must not hint at what is being tested.
