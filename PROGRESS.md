# Progress tracker — Claude Code Master Plan

**Goal (Q3 2026 business objective):** complete **all 5 phases** of
[`claude-code-learning-plan.md`](./claude-code-learning-plan.md) by **Wed 2026-09-30**.
**Cadence:** ~1 hr/day, **weekdays only**, front-loaded.
**Weekends:** off the plan. Saturday = *optional* catch-up if a weekday slipped; **Sunday always off.**
**Evidence:** commit after each session — the git log is the proof of progress for the OKR.
**▶ Next session (resume here — current pointer is item 6 below; items 1–5 are history/parked):**
1. ✅ **DONE — `CLAUDE.md` box.** Personal `RPA/CLAUDE.local.md` imports `@_laj/rpa-architecture/README.md`; confirmed loaded (behavioral test — Claude recited executables / WCF `9296` / REST `7047` from memory, incl. deep specifics only the doc has). git-ignored via `.git/info/exclude`; zero team footprint. *Optional Step 2 (team citizenship):* PR a **lean Architecture section** into the team `CLAUDE.md` — **inline the text** (teammates lack the git-ignored `_laj` import target) or use a committed `.claude/rules/architecture.md`.
2. *Optional skill polish:* make `architecture-view` **emit an index** templated on your own Orchid go-by (`experiments/orchid/docs_dev/README.md` — Purpose & Scope → "just sketches" caveat → 4+1 sections + TOC), and **prefer SVG** output.
3. *Parked:* harden `repro-planner` (broad Bash/Write); apply the symbol-anchor rule to it.
4. *Learning experiment (informs #1):* run **`/init` on the fresh Orchid clone** — `experiments/orchid/` (gitignored throwaway; **open a session rooted THERE**, `cd experiments/orchid && claude`, NOT this learn-claude-ai session) to see what auto-bootstrap captures on a codebase you know. **Compare three ways:** `/init` output vs your hand-written `docs_dev/README.md` vs our `architecture-view`/`legacy-archaeologist` output → "what's auto-derivable vs needs-a-human vs needs-a-deep-read." Don't commit it (git history untouched); `rm CLAUDE.md` after. Directly informs how to hand-augment RPA's `CLAUDE.md` (#1).
5. ✅ **Mars Rover spec-driven exercise — COMPLETE (decided 2026-11-10).** Walking skeleton F1–F6 + **F7 (grid bounds + placement) done 2026-11-05** (commits `040ca06`…`c06d6a6`). **F8 (obstacles) and F9 (invalid / mixed-case input) are consciously DROPPED** — the practice goals were met at F7 (spec ideas are hypotheses, applied to our own plan); they stay in `SPEC.md` as out of scope. A Clojure port is Larry's personal side project, **outside this plan** (memory: `clojure-mars-rover-decisions`).
   - **F7 outcome (decisions in `SPEC.md`):** Earth-side simulator / pre-flight planner; bounded to keep radio contact; origin = landing site; square, edge-inclusive; wrap rejected; `grid.place(rover)` → `Placed(PlacedRover) | OffGrid`; `grid.execute(placed, cmds)` → `Completed(placed) | Halted(placed, index, command)`; a halt stops the batch. Accepted gaps (no constructor guard; `PlacedRover` doesn't record its grid) are documented in its docstring.
   - **Practice lessons banked:** (1) after the one real red, the remaining tests were *green on arrival* — proved by **mutation** (mutate, watch red, restore), not by inventing reds; (2) **mutation-harness gotchas**: clear `__pycache__` / `python -B` (same-size, same-second edits ran stale bytecode) and restore from a saved copy, never `git checkout` over uncommitted work; (3) **red-first migration with a compat shim**, tests migrated by the **rule of three** (one, two, then batch); (4) Python can't seal constructors → chose a docstring warning over a token guard (simplicity).
6. ✅ **DONE 2026-10-01 — the sequel skill:** crystallized [`notes/tdd-with-agents.md`](./notes/tdd-with-agents.md) into the **personal `tdd-pairing` skill** (user-level, both hosts; commit `6e78d57`). See finish-line **Session B** below. **▶ ALL DONE 2026-12-15 — plan complete; nothing is pending (optional experiments and housekeeping are listed in memory, not required). Earlier pointer (history): Session C (Phase-1 tool gaps: slash command, hook, `claude -p`, `/rewind`) — see the Finish-line plan below. The spec-driven synthesis is done; optional experiments D/E/F are in `notes/spec-driven-ai.md`.**
*(Done: RPA-diagram grading — approach validated, deep accuracy TBD as you learn RPA · `Sdk=Web`/`AddWindowsService` encode ✅ · RPA doc already lives in `_laj` ✅ · symbol-anchor rule ✅.)*

**Applied track — skill (log 2026-09-15):** harvested the review-relevant slice of
[`notes/legacy-workflow.md`](./notes/legacy-workflow.md) (the diagnosis + step 5) into **6 cue→check→why
rules** — a legacy-code reviewer's-lens *flavor* draft for Marcos's `pr-review` skill. Pasted into
`~/source/repos/skills/_laj/larry-flavor.md` (personal scratch; promote to
`pr-review/references/flavors/larry.md` once proven on real diffs + Marcos agrees the template-method
shape). Rules are hypotheses to test against live PRs; weight #3 (unexamined invariant) and #6
(Chesterton's fence) — the subtle catches the LLM misses. Rest of the note = a *separate personal
legacy-change skill*, later.

**Subagents (log 2026-09-16):** built the first custom subagents, both **read-only by construction**
(tools restricted → can't edit). `.claude/agents/note-distiller.md` (throwaway, `sonnet`, ≤5-bullet
distiller — grokked the mechanism: separate context, distilled return) and
`.claude/agents/legacy-archaeologist.md` (real: step-1 "understand first" mapper — inherits Opus for
judgment-heavy invariant-spotting; output contract tags `[observed]` vs `[inferred]` and leads with
the test-net verdict, directly countering the confabulation trap from `notes/legacy-workflow.md`).
Validated the archaeologist via a `general-purpose` **stand-in** (named agent needs a session restart
to register — `.claude/agents/` is scanned only at startup; `/agents` wizard is retired). Stand-in
nailed it on a mock "add `edit_file`" target: honest NO test-net, correct observed/inferred split,
mapped-not-designed, and caught the subtle wins (semantic blast radius ≫ code footprint; `.get()`
default silently masking wrong arg keys). Next: restart in a real legacy repo → run the named
`legacy-archaeologist` live. Later: house the full legacy workflow as a **skill** that dispatches it.

**Skill built (log 2026-09-19):** authored `architecture-view` — a Phase-1 skill-authoring rep + real
office tool. Draws 4+1 architecture diagrams (class, sequence, activity/parallel, component, package,
deployment, use-case) as **rendered PlantUML PNGs**, at a chosen altitude, delegating the read-heavy
sweep to `legacy-archaeologist`. Structure: lean `SKILL.md` + per-view `references/` (progressive
disclosure — the Marcos-relevant pattern). Disciplines baked in: observed/inferred edge marks;
"pick a slice, never the hairball"; per-view derivability (concurrency/parallel is the confabulation
danger zone); a **render step + PlantUML gotchas** ref (`rendering.md`); and an **architectural-lens**
option (`arch-models.md`) — Named model / **Unknown (default)** / Candidates-with-evidence, where
"Big Ball of Mud" is a valid verdict (don't confabulate a clean architecture). **Dry-run VALIDATED**
on the (Apache-2.0, self-authored) Orchid Python API cloned to gitignored `experiments/orchid/`:
produced a component view + a load-project→list-wells sequence, both rendered to PNG in gitignored
`_dryrun/`. Larry graded it a strong pass — it exposed the *real* dependencies (leaky facade, an
upward interop→units edge) vs his intended Imperative-Shell/Functional-Core, which motivated the
architectural-lens feature. Ship: copy `.claude/skills/architecture-view` to `~/.claude/skills/` on
BOTH hosts (WSL + Windows), fresh session to register.
Follow-up (same day): added an **evidence profile** to `arch-models.md` — quantifies the Candidates
lens as `X of N edges` per style (normalized %, explicitly NOT a probability/posterior — edges aren't
independent), computed from the observed edge inventory, debatable + updateable, with the mud fraction
doubling as a change-difficulty/coupling gauge. **Re-copy the skill to both hosts** (it changed).

**RPA run + discovery upgrade (log 2026-09-19b):** first live `architecture-view` run on RPA (in the
RPA-rooted session) MISSED the `RPA.Agent` executable and the `TrayClient`↔`RPA.Agent` **WCF** boundary
until Larry supplied it. Diagnosed: (a) WCF/IPC has NO static import edge (separate processes joined by
contract+config at runtime) — the skill's own predicted process-view blind spot; (b) prior *localized*
queries in that session anchored the altitude (context poisoning → Phase 0.3). Encoded the fix in a new
`references/discovery.md` + protocol wiring: **enumerate ALL executables/entry points first**, **hunt
IPC seams** (WCF `[ServiceContract]`+config, pipes, gRPC, REST, queues, shared DB), draw them as
explicit cross-process edges, **flag-and-ask when a seam should exist but no static edge does**, and run
discovery from a **fresh session**. Also: a user confirming a boundary is NOT evidence — ground it in
the contract/config. **Re-copy the skill to both hosts again.**

**Triage upgrade (log 2026-09-19c):** the fresh RPA discovery run found all 5 executables (recall fixed)
but over-included 2 peripheral/utility exes (red herrings) that skewed the assessment. Encoded the
precision fix in `discovery.md`: enumerate = recall, then **triage core-vs-peripheral with a stated
signal, present the list, and CONFIRM scope with the user before drawing** (core-vs-peripheral is domain
knowledge); compute the **evidence profile over the confirmed scope only** (peripheral exes skew N, not
just add nodes). Precision/recall pendulum made explicit. **Re-copy to both hosts.**

**Autonomous agent authoring (log 2026-09-21):** continued using `legacy-archaeologist` + `architecture-view`
on RPA. Also — **independently authored a new agent for real work: `repro-planner`** ("Turns a Jira bug
ticket into a MANUAL, human-executable reproduction plan before any diagnosis begins"). No hand-holding —
the pattern transferred. Design embodies the plan's disciplines: repro-before-diagnosis (= understand-
before-change / characterize-before-fix / RED-before-green — the repro plan is the human precursor to a
failing test), and "manual/human-executable" keeps the human as oracle (no confabulated repro). Composes
into a pipeline: repro-planner → (human reproduces) → legacy-archaeologist → fix behind a test. Strong
evidence toward the **Phase 1 exit** criterion (drive the whole tool surface). Open Q: does it read Jira
via the Atlassian MCP connector? (if so, that's the "connect one MCP server" practice item, in real use).

**Skill polish from grip-viewing the RPA doc (log 2026-09-21b):** viewed the RPA architecture doc via
`grip` (SVG renders fine through grip). Two output improvements prototyped in `RPA/_laj/rpa-architecture/index.md`:
(a) an **image-embedding index** so the deliverable is one viewable page (the README embedded no images);
(b) **grouped by Kruchten 4+1 views + a TOC** (Larry's ask; a view can hold several diagrams — Process has 4).
Confirmed **SVG > PNG** for these (vector: smaller + zoomable; PNG size balloons because sequence/activity
canvases get tall). Candidates to fold into the `architecture-view` skill itself: emit an embedding+TOC+4+1
index, and prefer SVG output. **Encoded now (Larry's sharp catch):** anchor evidence by **enclosing SYMBOL,
not raw line number** — lines rot silently at the next edit; a symbol survives edits and a rename is
git-recoverable; line optional+ephemeral; symbol-less files use a stable landmark. Applied to BOTH
`legacy-archaeologist` and `architecture-view`; `repro-planner` should get the same (his work agent).

## Finish-line plan (post-deadline — no date pressure)
Sep-30 deadline passed at **~65% complete** (of the whole 5-phase plan). **COMPLETE 2026-12-15: 100%** (shrunk plan; D and most of E consciously dropped; was ~88% earlier the same day; ~85% on 2026-12-12) (Session C done; was ~80% on 2026-12-03) (was ~75% on 2026-11-10; Mars Rover counted complete; spec-driven reading block done). By lens: capability ~85% · hours-weighted ~high-50s · raw checkboxes ~52% (15/29, up from 13.5) — the gap is mostly unticked readings and formal items; the applied work isn't a box. **Remaining:** none. The "stay current" note is written and its three routines are scheduled; D and E's other items were consciously dropped (Academy subagents+MCP, "TDD & AI gap" reading, synthesis and Session C all done); D/E decision resolved 2026-12-15 (memory: `revisit-sessions-d-e`). Not counted in the boxes: the DeepLearning.AI course, three Farley sources, and the `tdd-pairing` / `work-order` baseline edits. No dates now — just a
clean sequence to finish: **~5–6 focused ~1-hr sessions.** (The dated Week 1–4 schedule below is
**historical**.)

**Housekeeping first (quick, overdue):**
- [x] Cloud reminder routines (2026-11-03): **3:45pm Teams nudge disabled**; **7am Outlook nudge kept ON** with its prompt rewritten for the post-deadline finish-line plan (no deadline pressure; points at this file). Prompt's progress snapshot is frozen as of 2026-11-03 — refresh after milestones. — https://claude.ai/code/routines
- [x] Untracked compiled `.pyc` files; per-subproject `.gitignore` for kata + mars-rover (`01a8260`)
- [ ] Scratch cleanup when convenient (`experiments/orchid/`, `_dryrun/`) — see maintenance-backlog
- [x] Removed a stray mis-placed `architecture-view` copy at the Windows skills root (2026-10-01) — see maintenance-backlog

**Sessions (ordered by value / dependency):**
- [x] **A — Mars Rover — COMPLETE (2026-11-10)** — F1–F7 done (F7 `040ca06`…`c06d6a6`); **F8 obstacles + F9 invalid input consciously dropped.**
  (Original plan was F7–F9; the spec-driven practice goals were met at F7.)
- [x] **B — Crystallize the `tdd-pairing` skill** — ✅ **DONE 2026-10-01** (commit `6e78d57`). Built
  `.claude/skills/tdd-pairing/` (SKILL.md + `references/worked-examples.md` as the refinement seam)
  from `notes/tdd-with-agents.md` + the Mars Rover / String-Calculator reps. Encodes the double loop
  (outer acceptance wrapping inner red→green→refactor), the AI-gap self-checklist, Larry's planning
  idiom, and spec-ideas-as-hypotheses. Mirrored to **both hosts'** user-level (`~/.claude/skills/` +
  `C:\…\.claude\skills\`); now also referenced in the global `CLAUDE.md`. practice → note → skill ✅.
- [x] **C — Close Phase-1 tool gaps** ✅ 2026-12-12 — one custom **slash command**, wire one **hook**, run `claude -p`
  once, try `/rewind` once. Finishes Phase 1 to 100%. (1 session)
- [~] **D — Phase 3 formal** — **shrunk 2026-12-15 (Larry): consciously dropped** (eval, adversarial-review pass, Ronacher/Cherny skims; nothing kept). Original scope: write **one small eval** (checklist-based is fine — e.g. for
  `architecture-view` or the pr-review skill) + a real **adversarial-review** pass (implement agent +
  separate review subagent); skim Ronacher / the Boris Cherny talk. (1–2 sessions)
- [x] **E — Phase 4 habit + completion** ✅ 2026-12-15 — **shrunk 2026-12-15 (Larry): keep only the "stay current" note and the final completion commit**; subscribe and Indragie consciously dropped. Original scope: subscribe to Willison's blog / an agentic newsletter; read
  Indragie's macOS article (20m); write a "stay current" cadence into `notes/`; **final completion
  commit** 🎉. (1 session, light)

**Thanksgiving-week push (planned 2026-11-25; goal: finish before Mon 2026-11-30).** Days off: Wed 11/25 + Fri 11/27 (Thu = holiday). Focus shifted toward **spec-driven AI development**. Notes accumulate in `notes/spec-driven-ai.md` (per source: claim · vs our practice · one hypothesis to test).
- **Wed 11/25 (~6h):**
  - [x] 1. DeepLearning.AI "Spec-Driven Development with Coding Agents" (Paul Everitt / JetBrains; ~1–1.5h; skip PRO quiz) — compare with `tdd-pairing` / `legacy-change`
  - [x] 2. Dave Farley free (done 2026-11-26): "Acceptance Testing Is the FUTURE of Programming", "How to Actually Succeed with AI Development", Tessl essay "Vibe coding is not the best we can do". (*Correction:* "TDD with an AI Agent" is by Younes / The Software Cook, not Farley — optional, ~1h, unwatched.) → decide on his paid course 404 (ATDD, £599; Black Friday code `BFCM2026` 30% off until 11/30)
  - [x] 3. Uncle Bob "Agentic Discipline" (watched 2026-11-26; notes: `notes/agentic-discipline.md`)
  - [x] 4. Willison Testing & QA ✅ 2026-12-03 · Harper Reed ✅ 2026-11-27 · GitHub Spec Kit intro ✅ 2026-12-03 (deeper read deferred) → **next: cross-source synthesis in `notes/spec-driven-ai.md`**
  - [x] 5. Session C ✅ 2026-12-12 — slash command `.claude/commands/where.md` (`/where`); hook = `PostToolUse` Edit|Write logger in `.claude/settings.json` (fired on a real edit; log `.claude/edit-log.tsv`, git-ignored); `claude -p "/where"` run headless with read-only `--allowedTools`; `/rewind` used (removed a throwaway file; hook log is outside rewind's scope). The `con:pr-review` per-reviewer hook was *not* counted — a real `settings.json` hook was wired instead.
  - [x] 6. Cross-source synthesis ✅ 2026-12-04 (`notes/spec-driven-ai.md`). Adopted: finish gate + product-path acceptance in `tdd-pairing` (3 copies identical); trial: constitution header; optional experiments D (hidden tests), E (hypothesis log), F (spec-only re-run of F7 — the most informative).
- **Fri 11/27 (~5h) — NOT DONE, under review:** Session D (eval + adversarial review; optional executable-acceptance rep — behave/pytest-bdd) → Session E (subscribe, Indragie, stay-current note, final commit 🎉). Larry says D/E seem less valuable: **ask do / shrink / drop when reached** (memory: `revisit-sessions-d-e`).
- **Also pending:** `work-order` has no git home (user-level copies only); Windows copies of `tdd-pairing` / `work-order` are ahead of WSL (CON-2551 lessons) — decide whether to sync.
- **Done 2026-12-03 outside the boxes:** added "baseline first" to `tdd-pairing` and `work-order`; found that the *live* `con:pr-review` plugin already runs tests (an edit to the unloaded personal copy was reverted; lesson: confirm which copy is loaded).
- Clojure port questions parked (memory: `clojure-mars-rover-decisions`).

**Reading (Larry *wants* to do these — not skipped; sequence when we reach them):** the Phase-2 list
(Martin "Clean AI" video, Harper Reed, Willison red/green, GitHub Spec Kit) and the Phase-3 readings.
They deepen the *why* behind the practice already done; fold into sessions A/D or their own slot.

---

## Time budget (reality check)
Remaining ≈ **~17 hours**. Weekdays Sep 8 → Wed Sep 30 (Mon Sep 7 is **Labor Day** — off) = **17 sessions** at ~1 hr ≈ 17 hrs.
→ **Fits within weekdays alone**, essentially zero slack. Front-load; a slipped weekday gets caught up on a Saturday, never by cramming Sunday.

## Resource reality
- **Phase 0 close** = a guided read-through of the toy-agent scaffold ("see it done") — no code, no API key, no cost. (The hands-on *build* stays pinned by choice.)
- **Phases 1–4** = free reading + practice done **inside your work Claude Code** (the subscription you already have), on real/work repos. **No separate API key, no cost.**
- Only possible spend: the Robert Martin "Clean AI" video (Phase 2) — you may already have the queued episode; if paywalled, the free Phase 2 resources cover it (skippable).

---

## Week 1 · Tue Sep 8 – Fri Sep 11 · Close Phase 0 + Phase 1 foundation · ~5h
*(Mon Sep 7 = Labor Day — off. September Mondays are the 7th / 14th / 21st / 28th.)*
**Phase 0**
- [x] 0.1 — Read/understand the loop
- [x] 0.3 — Connect the loop to Claude Code (context engineering)
- [x] 0.2 — closed via **guided read-through** of the scaffold ("see it done", Python + Clojure)
**Phase 1 — close the tool-breadth gap**
- [x] Read official **"Best practices for Claude Code"** end to end
- [x] **DeepLearning.AI** "Claude Code: A Highly Agentic Coding Assistant" (all lessons watched; quiz is Pro-only, skipped)
- [x] Practice: real **CLAUDE.md** on RPA — authored an orientation doc (via `architecture-view` → `_laj/rpa-architecture/`) and wired it into RPA sessions via a personal **`CLAUDE.local.md`** `@import` (confirmed loaded via behavioral test — Claude recited the executables, WCF `9296`, REST `7047` from memory). No `/init` (RPA already has a team `CLAUDE.md`). *Optional Step 2:* PR a lean Architecture section into the team file. · ~0.5h
- [ ] Practice: use **plan mode** on a real multi-file change · (in flow)

## Week 2 · Mon Sep 14 – Fri Sep 18 · Finish Phase 1 + Phase 2 · ~6h
**Phase 1 (remainder)**
- [x] Anthropic Academy: **subagents** ✅ 2026-12-12 (`notes/academy-subagents.md`; comparison `notes/academy-subagents-vs-ours.md`) · **MCP** ✅ 2026-12-15 ("Introduction to Model Context Protocol", 10 lessons + quiz, badge; `notes/academy-mcp.md`; comparison `notes/academy-mcp-vs-ours.md`, hypothesis 16) · ~1h
- [x] Practice: **custom subagent** — built two read-only agents (`note-distiller`, `legacy-archaeologist`); slash command `/where` ✅ 2026-12-12 · ~0.5h
- [x] Practice: connect one **MCP server** ✅ (`repro-planner` reads Jira via the Atlassian MCP — read-only issue tools, in real use); hook ✅ and `claude -p` ✅ 2026-12-12 · ~1h
- [x] Practice: context hygiene — used `/compact` (mid-session save) and `/clear` (to de-poison the RPA discovery run) in real use · `/rewind` ✅ 2026-12-12
- [ ] **Phase 1 exit:** you can drive the whole tool surface, not just familiar paths
**Phase 2 — formalize the discipline**
- [x] Martin "Clean AI: Agentic Discipline" ✅ 2026-11-26 (your queued episode) · ~1h *(skip if paywalled)*
- [x] Harper Reed — "My LLM codegen workflow" ✅ 2026-11-27 · 20m
- [x] Willison — "Testing and QA" section (Red/green TDD, First run the tests, Agentic manual testing) ✅ 2026-12-03 · 30m
- [x] "TDD & AI: the gap between claim and practice" ✅ 2026-12-12 (`notes/tdd-ai-gap.md`; comparison §4d) · 15m
- [x] GitHub Spec Kit — skim ✅ 2026-12-03 (deeper read deferred) · ~1h
- [x] Practice: **spec → plan → red → green → refactor** — String Calculator kata + the Mars Rover spec-driven exercise (see below) (`experiments/kata-string-calculator/`) — 4 reps + a **requirements-judgment episode**: implemented the kata's "negatives raise" idea, watched it break existing tests, then *consciously dropped it* on physics grounds (negatives carry information). Lesson: spec ideas are hypotheses; a breaking existing test is the validation trigger; human domain judgment is irreducible. **`spec → plan` front half: DONE** via the **Mars Rover** spec-driven exercise
(`experiments/mars-rover/`) — outline-first recursion, explicit **non-goals**, conventions-as-hypotheses
(verify-with-expert), `SPEC.md` + `mars-rover.feature` living spec, behavioral-first-red / fake-it→triangulate
/ earned refactor / anchor + independent-oracle tests. **Walking skeleton F1–F6 green & committed;**
decision-heavy **F7–F9** (bounds / obstacles / invalid input) remain — a good focused next session (F7 done 2026-11-05). · ~1h

## Week 3 · Mon Sep 21 – Fri Sep 25 · Phase 3 · ~5h  *(`[~]` = consciously dropped 2026-12-15, with Session D shrunk)*
- [ ] Subagents & orchestration guide · 45m
- [~] Hamel Husain — "Your AI Product Needs Evals" · 1h
- [~] Ronacher — "Agentic Coding Recommendations" + "Agent Design Is Still Hard" · 1h
- [~] Boris Cherny talk — "Claude Code and the Evolution of Agentic Coding" · 18m
- [~] Practice: **adversarial review** (implement agent + separate review subagent) · ~1h
- [~] Practice: write one small **eval** (even checklist-based) for a repeated task · ~0.5h

## Week 4 · Mon Sep 28 – Wed Sep 30 · Phase 4 + completion · ~2h + buffer
- [x] Subscribe to Simon Willison's blog / *Agentic Engineering Patterns* ✅ 2026-12-15 (as a weekly emailed digest routine, not a subscription)
- [~] Read Indragie — "I Shipped a macOS App Built Entirely by Claude Code" · 20m
- [x] Write the "stay current" habit into `notes/` (cadence + sources) ✅ 2026-12-15 (`notes/stay-current.md`; routines: weekly Willison `trig_01AV9HtpzSB3S7Kz21iiqvvE`, monthly Academy `trig_01QFe1xzE7DezehVRfC4MfgX`, quarterly docs/releases `trig_01QRfZ68Jk3RfjqsxvaD4Mxs`)
- [ ] **Buffer:** mop up anything that slipped (a Saturday, if needed)
- [x] **DONE** — final commit marking 5-phase completion 🎉 2026-12-15

---

## Reminders (adaptive, reviewed weekly)
Rather than 25 reminders up front: schedule **one week at a time** (weekday mornings), then
review each Friday against this file + the git log. If the week went cleanly, keep them gentle;
**if you slipped, the next week's reminders get more insistent** (and can call out exactly which
boxes are overdue, read from the repo). Setup pending: preferred **time of day** and **channel**.

## Staying on the rails (aimed at "it's easy to forget")
- Block the **same weekday hour** on your calendar — the single most reliable fix.
- **Commit after each session.** The log is both your memory and your OKR evidence.
- Start each session by opening this file and doing the next unchecked box.
