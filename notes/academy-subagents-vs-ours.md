# Academy "subagents" module vs our agents — comparison (2026-12-12)

*Source: Larry's note `academy-subagents.md` only; I have not seen the module.*

**Larry's rule:** use a subagent when the work product stands alone and the journey does not matter. It returns an
answer to the caller. If you want the reasoning behind a recommendation, a subagent is the wrong tool; if you want only
the answer to a factual question, it is a great one.

**Against our agents**
- `note-distiller` fits the rule exactly: one file in, five bullets out, and the journey is discarded on purpose
  (that is also why it keeps the note out of the main context).
- `legacy-archaeologist` is the interesting case. The *journey* matters somewhat here, so the agent is built to return
  its journey in compressed form: a brief that separates what it **observed** from what it **inferred**. That is the
  workaround when you need reasoning from a subagent: make the evidence part of the answer.
- `repro-planner` (parked, broad Bash/Write) is the case the rule warns about: it is a *doer*, not an answerer, and
  its journey matters for trust. Supports the existing decision to harden it before more use.

**Where subagents do not fit our practice (same rule)**
- Implementation under `tdd-pairing`: Larry directs each test and design choice, so the journey is the point. Do not
  delegate it.
- Review: a second, unanchored read (the `pr-review` filter) works because the reviewer is not carrying our reasoning.
  That is an answer-only job, so it suits a subagent.

**Hypothesis (15).** Before building a new subagent, ask: "will I ever need to see how it got there?" If yes, either
return the evidence in the answer (as the archaeologist does) or keep the work in the main session. Test on the next
subagent proposed.
