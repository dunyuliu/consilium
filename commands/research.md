---
description: Self-paced deep research on stuck or open work for a stated budget — dunyu-liu reads what changed since last time, searches the literature, evaluates candidate routes with cheap experiments, and loops until one route wins or the budget ends. Triggers — `research <budget>`, `research <budget> <row or question>`, e.g. `research 12h`.
---

Invoke `dunyu-liu` in research mode, fresh, on the row or question passed; with none, on the board's rows that are stuck, open questions, or failed twice. He states how he read the budget (default `until one route wins`) before spending it.
Each round: what changed, search, routes, the recommended route's cheapest discriminating experiment (run, under a timeout, sized against shared CPU, memory and disk), ranking updated with its result; the note is committed each round, so an interrupted run resumes from it, never from memory.
This session self-paces it: a heartbeat armed at launch (re-armed after any restart) resumes him or seeds a fresh one from the note each round; it stops when one route wins by its kill criteria, the budget ends, or a round changes nothing twice.
He lands no production code. The owner gets one brief at the end: one numbered decision per question, recommended route first, plus proposed board rows with evidence commands. Under `/autopilot`, `wei-lin` dispatches this with the owner's pre-flight OK.
