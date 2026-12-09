# Release notes — v1.32.0 — 2026-12-09

## 1. Version and date
v1.32.0, cut 2026-12-09, minor bump over v1.31.0 (`c53e4ea`). Minor because
the range adds a command, `/research`.

## 2. Summary of scope
Seven commits since v1.31.0 (`c53e4ea..5c96067`):

- `c6e4245` (#208): post-tag follow-up for v1.31.0 — CI run and release-gate
  rows transcribed into its note.
- `a7c9d26` (#209): four v1.31.0 audit findings — `/cleanup` names no
  undefined tidy mode and edits no docs, `/autopilot`'s stop is the session's
  own, two wording gaps.
- `1e59a0d` (#210), `5c96067` (#214): inbox passes 2026-12-07 and 2026-12-09 —
  in-place sharpenings in `agents/wei-lin.md`, `agents/mira-volkov.md` and
  `commands/autopilot.md`; the ~200k hand-off is retired for the owner's
  auto-compact setting with compaction-safe state.
- `85ef895` (#211), `67c2f52` (#212), `a35b838` (#213): new
  `commands/research.md` — a self-paced research campaign above `/autopilot`;
  `dunyu-liu` conducts rounds and dispatches `wei-lin` to build and test routes.

This release's own contribution: the audit pass, five mechanical fixes (§5),
this note, the archive move.

## 3. Files added / removed / renamed / cleaned up
**Added**: `commands/research.md`, `release_notes_v1.32.0.md` (this file).
**Removed**: nothing. **Renamed**: `release_notes_v1.31.0.md` (root) →
`docs/release_notes_v1.31.0.md` (rule 8 archive).
**Modified** (range plus fixes): `README.md`, `PROJECT_RULES.md`,
`PATHWAY_FORWARD.md`, `docs/maintainer.md`, `docs/user/commands.md`,
`agents/{wei-lin,dunyu-liu,mira-volkov}.md`, `commands/{autopilot,cleanup}.md`,
`evals/cases/` (inbox-pass fixtures).

## 4. Content updates to master documents
`README.md` roster, `docs/user/commands.md` and `docs/maintainer.md` Layout
now carry `/research` (Layout line added by this release, §5). Board:
`grep -c '| VERIFIED |' PATHWAY_FORWARD.md` 14, `'| BROKEN |'` 0, 36 rows —
identical at v1.31.0. Several rows were re-dated 2026-12-07 (open issue 2).

## 5. Audit findings and fixes
`victor-reyes` audited `v1.31.0..5c96067` with `zofia-kaminska` and
`sophia-okafor`: 19 findings — 0 Critical, 7 Medium, 9 Low, 3 Advisory.
`bash tests/check.sh`: 1550 passed, 0 failed.
**Applied (5, mechanical)**: #4 Layout line for `commands/research.md`
(`docs/maintainer.md`); #10 README `/cleanup` row no longer says "Report-only
tidy"; #11 `/research` usage shown as `research [budget] [goal]`; #13
"rate-and-state" re-joined in `agents/dunyu-liu.md`; #16 rule 28 index no
longer cites retired board row 33.
**Deferred (14)**: see §6.

## 6. Remaining open issues or pending items
Judgment items, owner's call; none invented:
- **#1 Medium** `agents/dunyu-liu.md:3` "each dispatch needs the owner's OK"
  vs `commands/research.md:6` (owner's goal is the Go for every route,
  including `wei-lin`).
- **#2 Medium** `PATHWAY_FORWARD.md` ~15 rows re-dated 2026-12-07 while evidence
  reads "Re-run 2026-11-05"; no proof the commands were re-run.
- **#3 Medium** `release_notes_v1.31.0.md` was edited after its tag (#208);
  rule 8 text says never rewritten.
- **#5 Medium** (suspected, not run) `/research` dispatches three levels deep;
  a nested subagent may lack the Agent tool.
- **#6 Medium** (suspected) autopilot's session duties (recycle, checkout
  sync, re-arm on `NO WAKE ARMED`) do not travel with `/research`'s `wei-lin`.
- **#7 Medium** no fixture covers research mode; `dunyu-001` STALE, `wei-012`
  NEVER RUN. Stage, run and grade by a human (mechanical, needs live dispatch).
- **#8 Low** default budget "until the goal is met or no route is left" is
  open-ended; **#9** dunyu-liu's description excludes fixing existing
  pipelines; **#12** `docs/user/commands.md:7` boundary list omits
  `/research`; **#14** step 4 "run a discriminating spike" vs step 5 "you build
  nothing"; **#15** bare agent first-name wording in `README.md:115` and
  `docs/user/commands.md:30` (zofia and victor disagree).
- **#17 Advisory** rules 8, 11, 21/21a not mechanically checkable as written;
  **#18** the v1.31.0 note's ~200k hand-off is retired at HEAD (this note
  records the retirement, §2); **#19** CI links carry the repo owner's handle
  (precedent in v1.23.0-v1.25.0).
- Not run: no live dispatch of any fixture (`bash evals/run.sh list`: 9
  stale, 37 never run).

## 7. Totals or cost changes
`cat agents/*.md commands/*.md | wc -l`: 5779 lines, v1.31.0 had 5782 (-3).
Ceiling 5754, limit 5869, Check 37 green; overrun +25 lines (inside 2%).

## 8. Assumptions used
None beyond what the commands in this note produced.

## 9. CI run this release was gated on
`check` run https://github.com/dunyuliu/consilium/actions/runs/48362971274 —
conclusion `success`, SHA `2e59b68b3ee9b5f7c6127e783ae197a8abe4cec7` (the
tagged commit, release PR #215's squash merge). Pre-merge branch run on
`ce69a05`: https://github.com/dunyuliu/consilium/actions/runs/48362830440,
`success`.

## Trend since v1.31.0
- **Gate assertions.** `bash tests/check.sh`: v1.31.0 tag checked out in a
  detached worktree 1627 passed, 14 failed (that run's failures were not
  diagnosed; the v1.31.0 note recorded 1638 passed at `9730780`); this tree
  1550 passed, 0 failed. Counts are not comparable across commits (checks were
  retired and added); direction: better on failures (14 to 0).
- **Fixture verdicts.** `bash evals/run.sh list` and `score` at both: 9 stale,
  37 never run, 0 current. Unchanged.
- **Tracked text lines.** `git diff --shortstat v1.31.0 -- '*.md' '*.sh'
  '*.py'` excluding release notes: 16 files, +144/-97 (net +47); prompts
  alone (`agents commands`) +72/-75 (-3).
- **Board currency.** 14 VERIFIED, 0 BROKEN, 36 rows at both. Unchanged; blank
  last-checked not re-counted.
- **CI green-on-first-try rate.** `gh run list --created ">=2026-11-16"`: 30
  runs, 30 `success` — 30/30 (re-runs not distinguishable from this listing).

Reports, does not gate. Tracked lines grew +47 net while prompts shrank 3 and
gate failures fell to 0, but fixtures and board did not move: modest growth
without proportional verification gain (research mode has no fixture, #7).

## Work record
- audit: victor-reyes's report on `v1.31.0..5c96067` — "19 findings: 7 Medium,
  9 Low, 3 Advisory; no Critical, nothing blocks the release".
- correctness: victor's own prompt read plus sophia-okafor; suspected
  architecture risks #5, #6 unrun, listed in §6.
- conciseness: kai-fischer — prompts diff net -3 lines, acceptably tight; three
  small restatements left for the owner (they sit beside deferred #1, #14).
- fixes: 5 mechanical applied, 14 deferred to §6.
- docs: README, commands doc and Layout reconciled against disk (25 command
  files); board dates unverified (#2).
- refactor: kai-fischer, scoped to the changed prompt hunks — nothing needed
  (duplications are mid-line, zero line saving).
- rules: zofia-kaminska — no rule violation in range; one rule-book health
  defect fixed (#16); rules 8, 11, 21/21a unenforceable as written (#17).

## Release gate
`bash tests/release_gate.sh release_notes_v1.32.0.md`: `release gate: 5 passed,
0 failed, 0 skipped`.
- tree: clean, one worktree, no lock, level with upstream
- ci: green on `2e59b68b`
- publish: v1.32.0 pushed and pointing at `2e59b68b`
- release: GitHub Release exists for v1.32.0
- clone: PASS `2e59b68b3ee9b5f7c6127e783ae197a8abe4cec7` — pre-tag clone under
  an empty `HOME`: README's install block exited 0 and `bash tests/check.sh`
  gave 1551 passed, 0 failed
