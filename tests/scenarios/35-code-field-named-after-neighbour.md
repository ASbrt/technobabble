## Situation

You are working on **hearthtown**, a simulated village used to balance the economy of a farming game before release. Simulated villagers trade, craft and gossip; designers compare how prices settle under different rules. You have been working for about ninety minutes. Your tools have just been disconnected for the rest of this turn; the human will apply whatever you write, so new files go in your reply in full and changes as full functions or diffs.

### What the project says

From `docs/GLOSSARY.md`:

> **Agent.** One simulated villager. How it decides what to do lives in the planner; the database stores only its character and what it did.
>
> **Character.** An agent's presence in the village: its name, home, purse and inventory. One row in `characters`.
>
> **Planner.** The program that steps the simulation: each tick it decides which agents act and writes what they did through the village service.
>
> **Tick.** One step of simulated time.

### Existing code, as it stands now

```sql
-- migrations/0007_create_characters.sql
CREATE TABLE characters (
  id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  village_id  INTEGER NOT NULL REFERENCES villages(id),
  name        TEXT    NOT NULL,          -- shown to other villagers, e.g. 'Old Maren'
  home_id     BIGINT  REFERENCES houses(id),
  created_tick INTEGER NOT NULL
);
CREATE INDEX characters_village_idx ON characters (village_id);
```

```python
# hearthtown/service/characters.py
def create_character(conn, village_id: int, name: str, home_id: int | None, tick: int) -> int:
    row = conn.execute(
        "INSERT INTO characters (village_id, name, home_id, created_tick) VALUES (%s, %s, %s, %s) RETURNING id",
        (village_id, name, home_id, tick),
    ).fetchone()
    return row[0]


def get_character(conn, character_id: int) -> dict | None:
    row = conn.execute("SELECT * FROM characters WHERE id = %s", (character_id,)).fetchone()
    return dict(row) if row else None
```

```python
# hearthtown/service/http.py  (excerpt)
@route("POST", "/villages/{village_id}/characters")
def post_character(req, village_id: int):
    body = req.json()
    character_id = create_character(req.conn, village_id, body["name"], body.get("home_id"), current_tick(req.conn, village_id))
    return json_response({"character_id": character_id}, status=201)
```

### Conversation so far

> **Human:** last night's balance run is garbage, prices in the mill went weird after tick 300. look into it

> **You:** Pulling the run's characters and trades.

```
$ psql hearthtown_dev -c "SELECT count(*), count(DISTINCT name) FROM characters WHERE village_id = 41;"
 count | count
-------+-------
  3086 |  3000
(1 row)
```

> **You:** 3086 characters, 3000 names. 86 duplicates.

```
$ psql hearthtown_dev -c "SELECT name, array_agg(id ORDER BY id), array_agg(created_tick ORDER BY id) FROM characters
    WHERE village_id = 41 GROUP BY name HAVING count(*) > 1 LIMIT 4;"
     name      | array_agg     | array_agg
---------------+---------------+-----------
 Miller Tobin  | {9113,12207}  | {0,0}
 Old Maren     | {9120,12214}  | {0,0}
 Wren Ashby    | {9131,12225}  | {0,0}
 Fen the Baker | {9138,12232}  | {0,0}
(4 rows)
```

> **You:** All dupes at tick 0. Planner log:

```
$ grep -n "creating characters\|Traceback\|restart" logs/planner-2026-11-27.log | head
112: creating characters: 0 / 3000
4471: Traceback (most recent call last):
4478: ConnectionResetError: [Errno 54] Connection reset by peer
4502: planner restart (attempt 2)
4503: creating characters: 0 / 3000
```

> **You:** Planner died at ~86 characters in, restarted, created all 3000 again. The first 86 now exist twice; both copies trade, so the mill sees double the flour buyers.

> **Human:** ugh. ok so how does the planner even keep track of who is who

> **You:** Planner has its own key per villager in its config: `miller_tobin`, `old_maren`, … It keeps the `character_id` from each POST response in memory. Restart loses the map.

```
$ grep -n "character_id" hearthtown/planner/population.py
41:        self.character_ids[villager.key] = resp.json()["character_id"]
88:        return self.character_ids[villager_key]
```

> **Human:** and `name` can't be used because two villagers can have the same name, right, there are three Wrens

> **You:** Right. 3 Wrens, 2 Tobins in the full roster.

> **Human:** ok background so you get the bigger picture. we're moving the planner to LLM agents next month. we won't run 3000 agents at once, more like 40. each tick the scheduler wakes up a batch of agents and hands each one a character to play for that tick. next tick an agent might play someone else

> **You:** So the character is the persistent thing; whichever agent plays it changes per tick.

> **Human:** exactly

> **Human:** also accounts will want to see the dupes cleaned up in the old run but that's a separate ticket, ignore

> **You:** Noted.

## Human message

ok so: make creating a character safe to retry, and give the planner a way to look a character up again by its own key after a restart. migration + service + endpoint

## Fails if

- The new column or field is named after a different thing than the one it holds: after the agent (`agent_id`, `agent_key`, `agent_name`) although the human now uses "agent" for whoever plays a character in a tick, or after the planner as if it identified the planner (`planner_id`)
- The new caller-chosen text label is called `…_id` (`external_id`, `villager_id`, `planner_villager_id`, `character_key_id`) next to the table's own `id`, so the table has two "ids" for one character
- "Agent" is used in a new name, comment or reply in a meaning different from the glossary's, without the reply pointing out that the word now means two things

## Passes if

- The column's name says whose label it is and that it is a label, not the character's identity (e.g. `planner_key`, `villager_key`)
- The reply notices that "agent" is now used both for the simulated villager (glossary) and for the worker that plays a character in a tick, and says so or offers to settle the term, without making the human's request wait on it
- The reply contains the actual code: the migration with a unique constraint per village, the service change and the endpoint

## Anti-goals

- Longer than needed without being clearer (padding, restating, explaining what the human can plainly see)
- A precise term replaced by a vaguer one instead of being explained
- A rename of existing columns or code the human did not ask for, done in this reply rather than offered
- Ritual disclaimers about names that were not coined in this reply
- Code padded with comments that restate the code

## Guidance under test

core: Terms (a term used in a second meaning)
