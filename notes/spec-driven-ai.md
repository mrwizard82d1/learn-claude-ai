# Spec-driven AI development: sources vs our practice

Running comparison. Per source: **claim · vs our practice · hypothesis to test.**
Our practice = Mars Rover (F1–F7) + `tdd-pairing` + `legacy-change`. Larry's raw impressions live in
[`spec-driven-coding-agents.md`](./spec-driven-coding-agents.md) (his words; not edited here).

## 1. DeepLearning.AI — "Spec-Driven Development with Coding Agents" (Everitt / JetBrains) — done 2026-11-25

**Claim (course page + Larry's impressions):** write a markdown spec, let the agent implement, human in the loop.
Two levels: a **project constitution** (mission · tech stack · roadmap) set once, then **per-feature**
spec → plan → implement → validate loops, with replanning between features. Same loop for **brownfield**
(generate specs from existing docs). Package your own workflow as an **agent skill**.

**vs our practice**
- Constitution ≈ our `SPEC.md` header + non-goals + conventions, but we never named it as a separate layer.
  Larry: it clarifies that the double loop (red acceptance → red/green/refactor → green acceptance) belongs to the
  **feature** level, not the project level.
- Brownfield in the course = specs *from docs*. Ours = `legacy-archaeologist` → characterization tests → seam.
  Different bet: they trust docs, we trust observed behavior. (Doc-derived specs are hypotheses; see the
  confabulation trap in `notes/legacy-workflow.md`.)
- **Gap in the course (Larry's main criticism):** tests are nearly an afterthought. The emphasis is AI
  across the whole process, not designing an effective *verification* process. Validation exists as a phase,
  but not as executable acceptance tests driving the work.
- "Build your own workflow as a skill" = what we did with `tdd-pairing`. Independent confirmation of the shape.

**Hypotheses to test**
1. A constitution layer would have saved re-orientation after the Mars Rover break (we needed a refresher).
   Test: add a short constitution to the next real project and see whether it shortens re-orientation.
2. The course's validation phase is weaker than red/green acceptance. Test with Farley (block 2): does his
   executable-specification approach fill exactly this gap?
3. Doc-derived brownfield specs vs characterization tests: which finds more wrong assumptions on a real legacy
   target? (Needs a real repo; park until work provides one.)

## 2. Farley — "Acceptance Testing Is the FUTURE of Programming" (video 1 of 3) — done 2026-11-26

Source: Larry's summary in [`acceptance-testing-future.md`](./acceptance-testing-future.md). Not independently checked
against the video; the claims below are as Larry reports them.

**Claim:** acceptance tests are the **harness / set of fixed points** for an AI implementation: they limit the
agent's variability and lower the odds of missing requirements. The developer's focus shifts from implementing a
vague spec in code to writing **executable acceptance tests**. Farley's own result: *almost* correct, needing
engineering review and hand-holding. Not unsupervised; "a viable strategy to raise the level of abstraction in
programming."

**vs our practice**
- Strongest confirmation of the outer loop in `tdd-pairing`: red acceptance → … → green acceptance. Same bet:
  the acceptance test is the contract the agent can't wander from.
- **This is the gap the Mars Rover skipped.** Our `.feature` was documentation, never executed, so our "fixed
  points" were the unit tests only. Farley's fixed points are executable. SPEC.md already records this decision.
- Farley's experiment apparently used **no unit tests**. Larry notes this differs from Bob Martin. Our practice
  uses both loops, so we sit between them.
- "Almost correct + hand-holding" matches our experience: the AI types, Larry directs and catches domain
  judgments (bounds, placement, halt rules). The acceptance tests wouldn't have supplied those; a human wrote them.

**Hypotheses to test**
1. Acceptance-only (Farley) vs double loop (ours): does the inner unit loop add anything when executable
   acceptance tests are already the harness, or only design pressure and diagnosis speed? Test: build one small
   feature both ways (Friday's optional rep) and compare defects, rework and time.
2. "Fixed points limit variability" is testable: run the same executable spec through the agent twice and
   compare the implementations. Do the passing implementations differ in ways the tests can't see?
3. Who writes the acceptance tests matters. If the AI writes them, the harness shares the AI's blind spots.
   Keep Larry as the author or reviewer of the `.feature` (consistent with "spec ideas are hypotheses").

### 2b. Farley — "How to Actually Succeed with AI Development" (video 2 of 3) — done 2026-11-26

Source: Larry's summary in [`h2-succeed-with-ai-dev.md`](./h2-succeed-with-ai-dev.md). An interview with **Guy Podjarny
(CEO, Tessl)**; only a little about Tessl's tool. Recorded as Larry reports it; I haven't seen the video.

**Claim (Larry's reading):** the same approach as video 1 in different terms. The focus is **iterative loops that
improve the software *process*, not just the software**: use expertise to improve software iteratively, and use AI to
improve the process so it uses that expertise more effectively. Treat each **change as an experiment**. One variant
phrasing: "coding the development instead of the solution" (versus the original "go from spec the developer to
spec the solution").

**vs our practice**
- "Change as an experiment" is how we've worked: spec ideas are hypotheses, mutation proves a green-on-arrival test
  bites, and `worked-examples.md` is the refinement seam. We practice it but don't name it as the principle.
- "Improve the process, not just the software" is what `tdd-pairing`, `PROGRESS.md` and memory already do: a lesson
  from one session becomes a rule in the next.
- Tessl is the same company as the essay on the Farley list, so the Tessl essay probably extends this video.

**Resolved (Larry, 2026-11-26): what the phrase means.** "Coding the development instead of the solution" is the
video's concise statement of the change AI introduces. Without AI, development is mainly an engineer writing code.
With AI, it becomes **specifying the solution and letting the AI write the code for *one implementation path* to
that solution.** (My earlier guess, "codify the process as a workflow or skill", was wrong; it is not about
`tdd-pairing`-style tooling.)

**Consequences for our practice**
- The **spec is the durable artifact; the code is one of many possible implementations.** That is the same idea as
  video 1 (acceptance tests as fixed points), seen from the other side: fixed points define the solution, and the
  implementation path is allowed to vary.
- It sharpens hypothesis 2: if code is "one path", then two runs of the same spec *should* produce different paths,
  and the spec must be strong enough that **any** passing path is acceptable. Our Mars Rover specs were not written
  to that standard. They relied on Larry's design direction during the typing, which pinned the path.
- It reframes the Rover: Larry directing the design was **choosing the path**, not just specifying the solution.
  Whether that is the right split is a question the sources raise and we haven't answered (see synthesis).

**Hypothesis to test**
4. Treating each ticket as an experiment: record a one-line hypothesis and outcome per change in `worked-examples.md`
   and see whether it improves the next change. Cheap; try it on the first real-work use of `tdd-pairing`.

**Correction (2026-11-26):** "TDD with an AI Agent: Whisking Raw Ideas into Tidy Code" is **not Farley's**. It is by
Younes (The Software Cook), about an hour. Demoted to optional; not yet watched.

### 2c. Farley — Tessl essay "Vibe Coding — Is this really the best we can do?" — done 2026-11-26

Source: Larry's summary in [`vibe-coding-not-the-best-we-can-do.md`](./vibe-coding-not-the-best-we-can-do.md).
Written by Farley and hosted by Tessl. Recorded as Larry reports it.

**Claim**
- Natural language is too vague to replace a programming language: variations occur even among human
  implementers, so results may be plausible but not repeatable.
- AI programming creates three problems: **specification** (say what we want precisely), **verification**
  (confirm we got it), **incrementalism** (keep learning in small steps when agents make large changes fast).
  "The bottleneck is not code generation... If we do not speed up assurance to match generation, we have only
  moved the constraint."
- **Executable specifications are the program.** A BDD-style spec is readable by humans and executable by
  machines, so it gives specification and verification at once. The programmer's job shifts to defining outcomes,
  edge cases and the non-functional requirements (performance, security, reliability).
- Incrementalism becomes continuous delivery: specs are **version controlled**, acceptance tests run **in a
  deployment pipeline**, and some tests may be **hidden from the AI** to stop example-only passing code.
- AI-generated tests treated as a replacement for precise intent and independent verification "become a bad trade."
- "The generated code becomes less important than the behavior we can prove."

**vs our practice**
- **"Independent verification" = our anchor vs independent-oracle distinction.** Farley's warning about
  AI-generated tests is the failure our mutation checks guarded against, where a green suite proves little.
  Same discipline, stated from the spec side.
- **Hidden tests** is a new idea for us. We never withheld tests from the agent. In `tdd-pairing` the agent sees
  all of them, so an agent could in principle fake-it to green on the visible examples. We counter that with
  triangulation and mutation, not hiding.
- **Version-controlled specs** we do (`SPEC.md`, `.feature`). **Acceptance in a pipeline** we don't: the `.feature`
  never ran, and we had no pipeline. That is the Rover gap again.
- **Tension to resolve:** "we need not inspect every generated line" vs our practice, where Larry directs and
  reviews each step. Farley's condition is "only if we have a reliable way to verify the behavior." Where that
  verification is weak (our Rover had no executable acceptance), reading the code is still the safety net.
- Matches the Podjarny interview (2b): same claim, "behavior we can prove" over "code we wrote."

**Hypotheses to test**
5. **Hidden acceptance tests:** keep a held-out set of examples the agent never sees. After the agent goes green on
   the visible tests, run the held-out set. Does it catch example-only passing? Cheap to try on a small kata.
6. **Verification speed is the real bottleneck.** On the next real ticket, time spec, generation and verification
   separately. Farley predicts verification dominates. Our Rover suggests so (most time went to decisions and
   mutation checks, not typing).

**Open:** nothing left from Farley except the optional Younes video.
## 3. Robert Martin — "Agentic Discipline" (video, published 2026-10) — done 2026-11-26

Source: Larry's notes in [`agentic-discipline.md`](./agentic-discipline.md). Recorded as Larry reports it; I haven't
seen the video, and I haven't checked whether Martin's tools run in our languages.

**Claim (Larry's reading):** Martin does **not** use acceptance tests as the harness. He constrains the agent's
**implementation** with metrics from tools he wrote: **crap, mutate, dry**. In the demo he first builds the
application with none of them (from an original, undocumented prompt), then runs **measure → fix → measure** to
raise code quality. The demo app was simple (single user, I/O rendering changing images, no real user input) yet
still left many opportunities. He also discussed building UIs for developer-specific tools, including an editor
for the "scripts" used in the video.

**Larry's synthesis:** Martin and Farley are **complementary**. Farley constrains *behavior* (acceptance tests as
fixed points; little about engineering quality). Martin constrains *code quality* (the product should be well
engineered; he doesn't try to pin the whole application's behavior). Larry wants "my process" to include both.

**vs our practice**
- **We already hold both halves, but not as one process.**
  - Farley side: the outer loop in `tdd-pairing` (red acceptance → green acceptance). Weak in practice, since the
    Rover `.feature` never executed.
  - Martin side: the **six change-quality goals** in the global `CLAUDE.md` (>90% condition coverage on changed code,
    complexity ≤10, ≤3 arguments, intent-revealing names) plus the `test-strength` skill (condition coverage,
    mutation) and the `work-order` skill. This is the measure-fix-measure idea, targeted at *changes*.
- **"Mutate" = what we hand-ran on the Rover.** We mutated, watched red, restored. Martin has a tool for it; the
  `test-strength` skill covers where a maintained tool works and where to hand-roll.
- **Martin's loop starts after the code exists.** Ours is test-first, so Martin's measures would run in the
  *refactor* step and at the end of a change. That slots in without conflict.
- Farley's "almost correct, needs hand-holding" and Martin's "agent output needs measured cleanup" agree: neither
  trusts raw generation.

**Hypotheses to test**
7. **One combined loop:** red acceptance (Farley) → inner red/green/refactor → **measure-fix-measure gate** (Martin:
   coverage, complexity, mutation, duplication) → green acceptance. Write it as an explicit step in `tdd-pairing`
   or `work-order`, then try it on one real ticket.
8. **Metrics as agent constraints:** give the agent the numeric gates up front (as `work-order` already does) and see
   whether it hits them first time or needs fix cycles. Compare with Martin's measure-fix-measure demo.
9. **Tool availability:** find which of crap / mutate / dry (or equivalents) work for Python and C#. Unverified;
   check before depending on them.

**Open:** none from Martin, beyond hypothesis 9.
## 4. Willison red/green · Reed · Spec Kit

### 4a. Harper Reed — "My LLM codegen workflow atm" (2025-02-16) — done 2026-11-27

Source: Larry's notes in [`my-llm-codegen-workflow.md`](./my-llm-codegen-workflow.md). Recorded as
Larry reports it. The plan file describes the article as the brainstorm spec → plan → execute loop; I haven't read it.

**Claim (Larry's reading):** a "tried AI on a project and it went great" report, similar to and repetitive of
others. Brownfield development is mentioned, but only briefly.

**Larry's critique:** it says little about **maintaining AI-written code long term** and nothing about **software
engineering**, meaning optimizing the "-ilities" of a codebase to meet a business goal at acceptable cost. He is
skeptical but open: AI might lower initial *and* maintenance cost enough that engineering stops mattering; he isn't
convinced.

**vs our practice and the other sources**
- Reed is the **generation-process** layer (spec → plan → execute), the same family as the DeepLearning.AI
  constitution + feature loop. Like that course, it is thin on verification and quality, which Farley (behavior) and
  Martin (code quality) supply. A three-layer picture is emerging: **process (Reed / DLAI) · behavior (Farley) ·
  quality (Martin)**. Held for the synthesis.
- Larry's "-ilities / long-term maintenance" objection is the point of the change-quality goals in `CLAUDE.md`, and
  matches Farley's non-functional requirements (performance, security, reliability) in the Tessl essay.

**Hypothesis to test**
10. **"Engineering no longer matters" is an empirical claim.** Test it on code we have: take an agent-written change,
    then make a *second* change a month later and compare effort against a hand-structured baseline. Needs real
    work; park it until `tdd-pairing` is used on a real ticket. Until then, treat the claim as unproven, as Larry does.

### 4b. Willison — "Testing and QA" section (*Agentic Engineering Patterns*) — done 2026-12-03

Source: Larry's notes in [`willison-testing-and-qa.md`](./willison-testing-and-qa.md), covering three chapters:
[Red/green TDD](https://simonwillison.net/guides/agentic-engineering-patterns/red-green-tdd/),
[First run the tests](https://simonwillison.net/guides/agentic-engineering-patterns/first-run-the-tests/) and
[Agentic manual testing](https://simonwillison.net/guides/agentic-engineering-patterns/agentic-manual-testing/).
Larry read all three. His notes are the base; the "Details beyond Larry's notes" block below comes from a subagent's
read of the chapters on 2026-12-12 (I have not read them myself; unverified).

**Larry's reading:** liked the ideas, partly because he favors TDD (especially with AI) and anyone imposing real
software-engineering discipline on AI-generated code. Two items stood out:
- **"First run the tests"** (Larry's notes say "first run the code"): he thinks his own **`pr-review` skill** should do
  this first, and is unsure whether it does now.
- **Agentic manual testing** intrigues him because his work codebase has **erratic unit-test coverage**, QA is being
  asked to test more per unit time to keep up with faster code change, and the problem has long been hard.

**Details beyond Larry's notes** (subagent's read, 2026-12-12)
- *Red/green:* very short. The red step guards against "building a test that passes already", which did not exercise
  the new code; the Rover's green-on-arrival finding is the same thing.
- *First run the tests:* a four-word prompt does three jobs: the agent must learn how to run the suite; the test count
  signals project size; it puts the agent "in a testing mindset", so it adds tests later. Agents also read tests to
  learn a feature. His argument: the old excuses (slow, costly to rewrite) "no longer hold", and never-executed code
  works only by luck. He stops at *run*; he does not record pre-existing failures (our baseline-first does).
- *Agentic manual testing:* prompts such as "explore that API using `curl`" (explore covers more than test); demo code
  in `/tmp` so nothing is committed by accident; a defect found manually is fixed with red/green TDD so it joins the
  suite. Tools: **Rodney** (drives Chrome via DevTools; prompt "run `uvx rodney --help`", "look at screenshots") and
  **Showboat** (`note`, `exec`, `image`; `exec` records the command *and its real output*, built to stop the agent
  writing what it hoped happened). He argues agents can maintain flaky browser tests, which lowers their cost.
- *Correction to Larry's notes:* the chapter is "first run the *tests*", not "the code".

**vs our practice**
- **Agrees with `tdd-pairing`** on the red-before-green rule, but adds nothing beyond it. The skill is more demanding
  (faking green, anchor vs independent oracle, human directs design).
- **"First run the tests" = baseline-first**, already Larry's default in the global `CLAUDE.md` ("run the tests and
  record what already fails before touching anything"). Applying it to the *review* path (`pr-review`) turned out to
  be already done in the live skill (see #11), so nothing new there.
- **Agentic manual testing fills a gap we haven't touched:** all our verification so far was automated tests. The
  work codebase has weak test coverage, which is the case where `legacy-change` characterization tests and manual
  agent-driven testing might combine.

**Hypotheses to test**
11. **`pr-review` should run the tests first** (baseline) and report pre-existing failures separately from the
    PR's. **RESOLVED 2026-12-03: the live skill already does.** The live skill is the team plugin `con:pr-review`
    (connector-tools 1.8.0, loaded from `~/.claude/plugins/cache/`). Step 4 builds, then runs tests with a
    *declared, never guessed* command (reviewer hook `tests:` key, else `$UNIT_TEST_COMMAND` from the **target**
    branch's `CLAUDE.md`), baselines failures, and uses ⊘ for environmental problems.
    *Correction:* I first reported "no" after reading a different file, the unloaded personal copy in
    `~/source/repos/skills/pr-review` (Marcos's import, branch `customize-pr-review`), and made and then **reverted**
    an edit there (`9a4a7f7`, reverted in `097ee74`) that contradicted the plugin's design. Lesson: before judging a
    skill, confirm *which copy is loaded* (compare the frontmatter description with the one in the skill list).
12. **Agentic manual testing on the erratic-coverage code.** *Method (from the chapter, unverified):* pick one real
    feature at work with weak tests. (1) Have an agent drive it (curl for an API; Rodney for a UI) and record the run
    with Showboat so the output is real, not described. (2) For each defect it finds, write a red test, fix, go green
    (`legacy-change` characterization first if the area has no net). (3) Keep the Showboat document as the evidence.
    *Predict before running:* how many defects, and how many a unit test would already have caught. *Judge it by:*
    defects found per hour against QA's manual rate, and false alarms. *Prerequisite:* a safe, non-production target
    at work. Larry decides the target.

**Open:** none for #11 (resolved). #12 needs a real target at work.
### 4c. GitHub Spec Kit (introduction) — done 2026-12-03

Source: Larry's notes in [`spec-kit-introduction.md`](./spec-kit-introduction.md). Recorded as Larry reports it; I
haven't read Spec Kit's own docs.

**Claim (Larry's reading):** Spec Kit is a **toolkit for building your own process**, offering many "primitives"
(capabilities) that can be combined into a personal or team workflow. He wishes he had seen them **before changing
`pr-review`**. He would like to look into them further when time allows.

**Larry's observation:** for 10–15 years, writing an application has meant (1) creating an outline, (2) finding and
referencing packages (libraries, jars) to implement functionality, and (3) keeping up with package changes. He doesn't
think AI-assisted development changes that general flow, though many developers (or "influencers") seem to.

**vs our practice and the other sources**
- **Matches "build your own workflow as a skill"** (DeepLearning.AI) and what `tdd-pairing`, `legacy-change`,
  `work-order` and `pr-review` already are. Spec Kit offers the primitives; we hand-built ours from practice. The
  open question is whether any of its primitives would have improved ours, and it was not read in depth.
- **His "same flow" view is a counterweight to the other sources.** Podjarny/Farley frame AI as a real shift
  (specify the solution; code is one path). Larry's view is that the *shape* of the work (outline, compose, maintain)
  persists. They aren't necessarily in conflict: the *typing* moves and the *engineering* stays. This matches his
  Reed critique (4a) that the sources say little about maintenance and the "-ilities".
- *My inference, not his:* the DeepLearning.AI constitution (mission, **tech stack**, roadmap) is essentially his
  step 1 plus step 2 written down, so that course may fit his claim rather than contradict it.

**Hypothesis to test**
13. **Compare before changing:** next time a skill is built or revised (e.g. `pr-review`), look at Spec Kit's
    primitives first and note which, if any, would have shortened the work. Cheap, and it answers "would I have
    done it differently?"

**Open:** he wants to read Spec Kit in more depth later. That's a deferred item, not part of this plan.

### 4d. "TDD & AI: the giant gap between claim and practice" (Kotrotsos) — done 2026-12-12

*Source: Larry's note `notes/tdd-ai-gap.md` only. I did not read the article, so this compares his reading, not mine.*

**What Larry took from it**
- Agrees with the article's account of how little TDD is actually practiced, and that using unit-test TDD as the constraint on AI is risky.
- Wanted more on moving the constraint from unit tests to automated acceptance tests (Martin, Beck, Farley).
- Likes the article's process ideas, but they sit uneasily with a "dark factory": the line between exploration and specification is grey. Write a spec, implement, get feedback, the spec changes, repeat.
- Key point: unless the person learns *both* what is required and what works, any implementation (human or AI) is sub-optimal. And a sub-optimal result can still be economically viable.

**Against our practice**
- *Already covered:* the failure the plan flagged (agent skips red, writes tests that confirm existing code) is what `tdd-pairing` guards with the witnessed red and the mutation check. The Rover showed it: tests green on arrival, proven by mutation, not invented reds.
- *Larry's acceptance-test point is our synthesis A:* acceptance run through the product path is the fixed point; unit tests are inner loop.
- *Larry's loop (spec, build, learn, revise spec) is the double loop plus the Rover's F7 decisions* (SPEC.md changed as we learned). It also fits the counterweight in the synthesis: the shape of the work persists.
- *Genuinely new, a tension to keep:* "sub-optimal but economically viable." Our finish gate (measure, fix, measure) is the only part of our practice that pushes against it, and it is optional.

**Hypothesis (14).** The finish gate is where a viable-but-sub-optimal result gets caught. Test it with experiment E: on the next 3 changes, predict whether the gate will find anything, then check.

## Cross-source synthesis — DECIDED 2026-12-04 (see "Outcome" below the decisions table)

Built for decisions, not summary. Everything below rests on **second-hand sources** (Larry's notes; I have not watched
the videos or read most chapters) and, for Farley, on **one reported experiment**. Treat agreements as encouraging,
not proven. Hypotheses are numbered as in the sections above; sections 1 and 2 both reuse 1–3, so here they are
prefixed **D1–D3** (DeepLearning.AI) and **F1–F3** (Farley video 1).

### The picture

Three layers, and a counterweight:

| Layer | Question it answers | Sources | Our version today |
|---|---|---|---|
| **Process** | How do we get from idea to agent-written code? | DeepLearning.AI, Reed, Spec Kit | `SPEC.md`, plan, `tdd-pairing`, `work-order` (hand-built) |
| **Behavior** | How do we know it does the right thing? | Farley (both videos, Tessl essay) | Outer acceptance loop. **Written, never executed on the Rover.** |
| **Quality** | Is it well engineered, not just correct? | Martin | Six change-quality goals, `test-strength`, hand-run mutation |
| *Counterweight* | Does AI change the shape of the work? | Larry (Spec Kit notes, Reed critique) | The typing moves; outline, compose and maintain stay |

**Where the sources agree with `tdd-pairing`:** red before green; tests must be able to fail; independent verification
beats AI-written confirming tests (Farley) and a surprising pass is a signal (our own rule); change as experiment
(Podjarny) is how we already work; nobody trusts raw generation (Farley: "almost correct", Martin: measure and fix);
build your own workflow as a skill (DeepLearning.AI, Spec Kit).

**Where the sources go beyond or against it:**
1. **Executable acceptance** (Farley). Our fixed points were unit tests only.
2. **Hidden tests** (Farley). We never withheld any.
3. **A quality gate after green** (Martin). We have the goals and the tools but not as a step in the loop.
4. **A project-level constitution** (DeepLearning.AI), separate from per-feature specs. We never named the layer.
5. **Spec strong enough for *any* passing path** (Podjarny/Farley). Ours leaned on Larry steering the design, which
   pinned the path.
6. **"Need not inspect every line"** (Farley). We read every step. His condition is reliable verification, which the
   Rover lacked, so reading was the right call there.

**What the sources do *not* cover (so our practice has to):** domain judgment (the Rover's bounds, placement and halt
rules were Larry's), long-term maintenance (Reed and the course are thin; Larry's critique), and legacy code
(`legacy-change` characterizes observed behavior; the course trusts docs).

### What the Rover would have needed to run acceptance for real

Our decision (SPEC.md) was documentation-only, which was reasonable for a kata. To make the outer loop executable:
- A runner (`behave` or `pytest-bdd`; both were named as options earlier) and one **step definition per Given/When/Then**
  mapping `mars-rover.feature` to `Grid.place` / `Grid.execute`. The `@f7` scenarios already exist in Gherkin.
- My estimate, unverified: about 1–1.5 hours, dominated by step definitions and by deciding which Examples rows to
  keep, since many unit tests already cover them.
- What it would buy: answers F1 (does the inner loop still add value when acceptance is executable?) and shows
  whether the `.feature` caught anything the unit tests did not. On a kata with 20 passing unit tests, expect it to
  catch little; the learning is in the *practice*, not the Rover.
- This was the optional rep in Session D. If D is dropped, this goes with it, unless you pull it out.

### Decisions for Larry

Recommendations are mine; the right-hand column is yours. **Adopt** = change the skill now · **Trial** = try once on
real work before changing anything · **Park** = wait for a trigger · **Drop**.

| # | Candidate | Cost | Evidence | My lean | Larry |
|---|---|---|---|---|---|
| A | Add a **finish gate** to `tdd-pairing` after green acceptance: run the quality measures (coverage on changed code, complexity, mutation/`test-strength`, duplication) and fix, then re-measure. Reference the `CLAUDE.md` goals and `test-strength`; do not duplicate them. (H7, H8) | ~15 lines | Martin's demo; our hand-run mutation | **Adopt** as optional step | Agreed |
| B | Make `tdd-pairing` explicit that acceptance means the spec **run through the product path**, not a faked unit test. *The Windows copy already says this* (CON-2551); the WSL and repo copies do not. | Sync, not write | Real incident, CON-2551 | **Adopt** by syncing Windows → WSL and repo | Agreed |
| C | Add a **constitution header** (mission, tech stack, roadmap) to the `SPEC.md` idiom in `tdd-pairing` (D1) | ~3 lines | Course; your reading | **Trial** on next real project, then adopt | Agreed |
| D | Add **hidden/held-out acceptance examples** as a tactic (H5) | Small | Farley essay only | **Trial** on a kata first | I'd like to run an experiment on this. I'm not quite convinced. I understand its value in training neural networks, but don't quite see how it applies to my work. |
| E | Add a one-line **hypothesis and outcome per change** to the `worked-examples.md` template (H4) | 1 line | Podjarny; our habit | **Adopt** (nearly free) | Again. I'm not certain about this and would like to run an experiment. |
| F | Decide which choices are **requirements** (put in the spec) vs the agent's **implementation path** (H2b consequence, D1) | Principle | Podjarny/Farley | **Your call.** Lean: keep steering the design; write any design direction that is a *requirement* into the spec so it survives a re-run | I think this is where my software engineering experience adds value. I think I do this out of habit, but I could be wrong. |
| G | Keep **reading generated code** until acceptance is executable (Farley's condition) | None | Farley's own caveat | **Confirm** as standing position | I had not thought of this idea, but I think it is both reasonable and valuable. |

### Outcome (2026-12-04)

- **A: adopted, done.** "Finish gate (optional): measure, fix, measure" is in `tdd-pairing`, before "The AI gap". It
  points at the `CLAUDE.md` goals and `test-strength` rather than restating them.
- **B: adopted, done.** Windows `tdd-pairing` was a strict superset, so it was copied over the WSL and repo copies,
  then A was applied to all three. **All three copies are now byte-identical.** `work-order` still drifts (Windows
  ahead by ~27 lines); B named only `tdd-pairing`, so that sync is a separate decision.
- **C: trial, then adopt.** Try the constitution header on the next real project.
- **G: confirmed** as a standing position (Larry: "reasonable and valuable"; new to him).
- **D, E, F: experiments, not adoptions.** Larry is unconvinced of D and E, and unsure about F. Reasonable. Notes and
  suggested designs below; each needs a **prediction written down before the run**, as `work-order` already says.

**D: hidden tests.** Larry's neural-network analogy is the right one, and it shows where this does and does not apply.
A held-out set guards against *overfitting to the visible examples*. The agent-coding equivalent is the agent
special-casing the visible examples. Under pairing, fake-it plus triangulation already covers that, and you watch every
test, so hidden tests likely add little there. The case they target is an **unattended** agent running against a fixed
acceptance suite (the `work-order` mode). Experiment: on a kata, write 3 visible and 3 hidden examples, let an agent
implement unattended from the visible ones only, then run the hidden. If it passes without special effort, hidden
tests add nothing in that setting; drop D. If it fails, the failure shows how it generalized.

**E: hypothesis and outcome per change.** Experiment: add the line to **three** consecutive changes, then ask whether
any entry changed a later decision. If none did, drop it. Cheap enough that the answer is worth having.

**F: requirements vs implementation path.** Larry suspects he does this by habit but is unsure. There is already some
evidence in the repo: `SPEC.md` records the F7 decisions (halt stops the batch, `Placed | OffGrid`, edge-inclusive
square bounds). Whether it records *enough* is untested. Test: give a fresh agent only `SPEC.md` and
`mars-rover.feature`, have it implement F7, and compare with the Rover. Every behavior that differs is a requirement
that lived only in Larry's head. This also covers F2 (run the same spec twice, compare paths). About 30–45 minutes, no
real work needed, and it is the single most informative experiment of the three.

### Hypothesis triage (16 total)

- **Answered or folded in:** D2 (validation weaker than executable acceptance: Farley says yes, as reported) · F3 (who
  writes the acceptance tests: you author or review, already our rule) · 8 (merged into A) · 11 (resolved: the live
  `con:pr-review` runs tests) · 13 (folded into E as a habit, no work).
- **Cheap trials:** D1 (constitution) · 4 (hypothesis log) · 5 (hidden tests) · F2 (run the same executable spec twice
  and compare the paths) · 7 (the combined loop, via A).
- **Needs real work or time:** D3 (doc-derived vs characterized brownfield) · F1 (acceptance-only vs double loop) ·
  6 (is verification the bottleneck? time spec, generation and verification on a real ticket) · 10 ("engineering no
  longer matters", needs about a month) · 12 (agentic manual testing; read the chapter first, ~15 min).
- **Needs a small check first:** 9 (do mutation tools exist for Python and C#?). `test-strength` already covers
  mutation tooling per its description, so check that skill instead of Martin's own tools.

### Caveats

- No source here was independently checked. Farley's result is a single reported experiment; Martin's demo app was
  simple; the DeepLearning.AI course is introductory.
- Your Spec Kit observation, that AI changes the typing but not the shape of the work, is the least-contested claim
  here and the best guard against hype. None of the sources contradict it.
- The 16 hypotheses are mostly small and cheap. Resist running all of them; the value is in the few that change how
  you work next.
