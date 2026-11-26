---
type: config
---

# Time categories

The Telegram bot sends your "what did you do since…?" replies, plus this whole file, to the AI model.
Each line starting with `- \`id\` **Label**` is a category. Edit the descriptions to fix how things get sorted;
add a line to add a category. Keep the ids lowercase with underscores.

- `study` **Study** — deliberate learning toward your goals: NeetCode, Hello Algo, Karpathy lectures and notebooks, Hello Interview, OSTEP, courses, papers read with intent.
- `build` **Build** — making things: side projects (Study Buddy, experiments), coding outside office work, writing.
- `job_apply` **Job apply** — job search: applications, resume edits, LinkedIn outreach, interview prep logistics, recruiter calls.
- `office_work` **Office work** — work for your employer, including meetings.
- `sustenance` **Life sustenance** — food, cooking, eating, bathing, toilet, getting ready, chores, groceries, tea or coffee breaks.
- `video_games` **Video games** — any gaming (CS2, Nintendo, …), also with friends.
- `exercise` **Walking / exercise** — walks, gym, sports, stretching.
- `travel` **Travel** — commuting and getting places.
- `leisure` **Leisure** — friends, family, going out, calls, playing with the cats, relaxing without a screen.
- `infotainment` **Infotainment** — Hacker News, tech blogs and videos, random articles and books read for curiosity rather than a goal.
- `entertainment` **Movies / shows** — movies, series, YouTube for fun, scrolling social media.
- `sleep` **Sleep** — night sleep and naps.
- `other` **Other** — anything that doesn't fit.

## Rules for unclear cases

- Judge by the activity, not the company: gaming with friends is `video_games`, with "with friends" in the description.
- A tutorial or video watched *for* a course or project is `study` / `build`; watched out of curiosity it's `infotainment`.
- Lunch with a walk: split it if times are given, otherwise use the main activity.
