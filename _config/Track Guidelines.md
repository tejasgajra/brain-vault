---
type: guideline
---

# Track Guidelines

The rules for every property in the vault. The backend and AI agents follow this file, and so should you when you edit properties by hand.

**Golden rules**
- Use the **exact lowercase values** listed here. Obsidian won't stop you typing something else, but the backend will ignore any value it doesn't recognise.
- **Never store a percentage.** Progress is always calculated from these fields plus the weights in [[_config/progress.yaml]].
- **`id` never changes**, even if you rename the file or folder.
- Dates are `YYYY-MM-DD`. Date-times are `YYYY-MM-DDTHH:mm` (24h, local time).
- An empty field means "not yet" (e.g. an empty `quiz_best` means the quiz hasn't been taken).

---

## NeetCode — Topic (`_topic.md` in each topic folder)

| Field | Values | Meaning |
|---|---|---|
| `id` | `nc-<topic>` e.g. `nc-greedy` | Stable ID |
| `type` | `topic` | |
| `track` | `neetcode` | |
| `order` | 1–18 | Position in the NeetCode roadmap |
| `theory` | list of Hello Algo section names | Everything to read for this topic |
| `theory_done` | list, a subset of `theory` (copy the exact names) | Sections you've finished |
| `quiz_best` | 0–100, or empty | Best quiz score; counts as passed at 70 or more |
| `status` | see below | |
| `started` | date | First session on this topic |

**`status` values**
| Value | Use when |
|---|---|
| `todo` | Not started |
| `in-progress` | You've started the theory or the problems |
| `done` | You consider the topic finished, even if a few problems are left |

`status` is your own label. Progress % is still calculated from theory, quiz and problems.

**Progress** = 15% × theory_done/theory + 15% × (quiz passed) + 70% × solved problem weight / total problem weight

---

## NeetCode — Problem (one note per problem)

| Field | Values | Meaning |
|---|---|---|
| `id` | `nc-<leetcode number>` e.g. `nc-860` | Stable ID |
| `type` | `problem` | |
| `track` | `neetcode` | |
| `topic` | the topic's `id` e.g. `nc-greedy` | Parent topic |
| `order` | 1, 2, 3… | Solving order within the topic |
| `lc_number` | number | LeetCode problem number |
| `difficulty` | `easy` · `medium` · `hard` | Weight: 1× · 3× · 6× |
| `status` | see below | |
| `solved_on` | date | First time you reached `solved` |
| `attempts` | number | Times you've sat down to solve it |
| `hints_used` | `true` · `false` | Whether you needed hints or the solution video |
| `time_min` | number | Minutes taken on your best solve |
| `url` | link | LeetCode page |

**`status` values**
| Value | Use when | Counts toward progress? |
|---|---|---|
| `todo` | Not tried yet | No |
| `attempted` | Tried but no accepted solution yet | No |
| `solved` | Accepted solution, and you understand it | **Yes** |
| `revisit` | Solved, but shaky: you want to re-solve it later | **Yes** (still counts as solved) |

Normal flow: `todo` → `attempted` → `solved`. Move a problem to `revisit` whenever a re-solve goes badly; it goes back to `solved` once you nail it.

---

## Lectures — Karpathy & System Design (`_lecture.md` in each lecture / tech / question folder)

| Field | Values | Meaning |
|---|---|---|
| `id` | Karpathy: `kz-01`…`kz-08` · Core Tech: `sd-tech-<name>` e.g. `sd-tech-redis` · Questions: `sd-q-<name>` e.g. `sd-q-bitly` | Stable ID |
| `type` | `lecture` | Also used for System Design articles and question breakdowns |
| `track` | `karpathy` · `system_design` | |
| `order` | number | Position in the course |
| `duration_min` | number | Total video length (or reading time for an article) |
| `watched_min` | 0 → `duration_min` | How far you've got |
| `revised` | `true` · `false` | Revision done |
| `quiz_best` | 0–100, or empty | Best quiz score; counts as passed at 70 or more |
| `url` | link | Video or article |
| `notebook` | a plain file name e.g. `makemore_part_3.ipynb`, or empty | Karpathy only: the lecture's Jupyter notebook in `~/Documents/studies/zero_to_hero_karpathy/` (shown in the app) |

**No `status` field.** It's calculated from the other fields, so it can never disagree with them:
| Calculated status | When |
|---|---|
| `todo` | `watched_min` = 0 |
| `watching` | 0 < `watched_min` < `duration_min` |
| `watched` | `watched_min` = `duration_min`, not yet `revised` |
| `revised` | `revised` = true, quiz not passed |
| `done` | `revised` = true **and** quiz passed |

**Progress** = 65% × watched_min/duration_min + 20% × (revised) + 15% × (quiz passed)

---

## OSTEP

To be decided. For now, tick the chapters you want in [[OSTEP/_Chapters]].

---

## Session (`_sessions/YYYY/MM/YYYY-MM-DD-HHmm-<item>.md`)

One note per study session. Create a new note each time and never edit old ones: sessions are your history (streaks, heatmap, hours per week).

| Field | Values | Meaning |
|---|---|---|
| `type` | `session` | |
| `track` | `neetcode` · `karpathy` · `system_design` · `ostep` | |
| `item` | `id` of the main topic/lecture e.g. `nc-greedy` | What the session was about |
| `kind` | `theory` · `problems` · `lecture` · `revision` · `quiz` | What you did |
| `start` / `end` | date-time | `end` stays empty while a session is running |
| `items` | list of `id`s e.g. `[nc-860, nc-53]` | Specific problems or lectures touched |
| `author` | `tejas` · `claude-code` · `antigravity` · … | Who wrote the note |

At most one session may have an empty `end` at a time (one active session).

---

## Study Journal (`Study Journal/YYYY-MM-DD.md`)

Written by the Telegram bot from your 10pm check-in taps. You can edit a note by hand, but keep the properties in this format.

| Field | Values | Meaning |
|---|---|---|
| `type` | `journal` | |
| `date` | date | The day the entry is about |
| `hours` | `0` · `0.5` · `1` · `1.5` · `2` · `3` · `4` (4 = "4h+"), or empty | Total study time that day; empty = not answered yet |
| `topics` | list of `neetcode` · `karpathy` · `system_design` · `ostep` · `other`, or just `nothing` | Courses you worked on. `nothing` (the "Nothing" button) means no study that day and sets `hours: 0` |
| `checked_in` | date-time | When you last tapped a button |
| `hours_source` | `tap` · `log` | `tap` = you pressed a button (always wins); `log` = study time summed from the time log |
| `time_log` | list of `"HH:MM-HH:MM · <category> · <what>"` | Your day, from replies to the bot's pings. Categories: `_config/time-categories.md`. Edit freely; keep the format |
| `source` | `telegram` | Who wrote it |

Your **target routine** (what you're aiming for, not what you do now) is `_config/routine.yaml`; the bot compares the time log with it.

A day with **no note** means no check-in. That's what the bot's nagging is based on. Anything you type to the bot is appended to the note body as `- HH:MM text`.

---

## Goal (`_goals/<name>.md`)

| Field | Values | Meaning |
|---|---|---|
| `type` | `goal` | |
| `track` | `neetcode` · `karpathy` · `system_design` · `ostep` | |
| `target` | an `id` (topic/lecture), or empty for the whole track | What the goal is about |
| `metric` | `progress` · `hours_per_week` · `items_done` | What's measured |
| `target_value` | number | e.g. `100` (progress %), `8` (hours/week), `5` (problems) |
| `due` | date, or empty for ongoing goals | |
| `status` | `active` · `achieved` · `missed` · `dropped` | |

---

## Adding a new value

To add a new status or kind, add it to this file **first**. Then update the backend's list of allowed values, so the vault and the code never drift apart.
