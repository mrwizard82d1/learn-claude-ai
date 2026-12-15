# Academy MCP module vs. what we already run

Based **only on Larry's `notes/academy-mcp.md`** and the repo's own agents. I have not seen the course. Anything marked *(my knowledge)* is general MCP background, not from the lesson; check it against the course before relying on it.

## What Larry's note says
- Three primitives: **tools**, **resources**, **prompts**.
- The lesson showed the plumbing in Python. Larry feels he could build a client (and maybe a server) for a task that fits.
- Open question: *what factors would make me implement an MCP client in C#, Java, Rust, or Clojure?*

## One refinement to the three primitives *(my knowledge)*
The MCP spec distinguishes them by **who decides to use them**:
- Tools: the **model** decides to call them.
- Resources: the **application** decides what to attach.
- Prompts: the **user** picks them (like slash commands).

Larry's wording ("tools called by Claude", "resources substitute into a prompt", "prompts for a specific task") matches this. Worth confirming the course says the same.

## Where we already use MCP
- `repro-planner` (work-only; copy at `_dryrun/repro-planner.md`, not in this repo's `.claude/agents/`) is an MCP **consumer**. Its `tools:` line allowlists six Atlassian tools, all read-only: `getJiraIssue`, `searchJiraIssuesUsingJql`, `getJiraIssueRemoteIssueLinks`, `atlassianUserInfo`, `getAccessibleAtlassianResources`, `fetch`.
- That is the **tools** primitive only. We use no resources and no prompts.
- Least privilege is by construction on the MCP side (allowlist). It is the `Bash` + `Write` grants that are wide (memory `harden-repro-planner`).
- Connector risk: the Atlassian server is on the deprecated `/v1/mcp` endpoint, removal 2027-03-01. The PyCharm server in this repo fails with ECONNREFUSED.

## Answering Larry's open question (client language)
Reasoning from first principles, not from the course:
- **Claude Code is already the client.** A custom client is only needed when building *your own* app or agent around the protocol. For most work use, the thing to write is a **server**.
- So the language question is mostly about the **server**, and the usual factors are:
  1. Where the logic and data already live (RPA is C#: a C# server sits next to the code and reuses its types).
  2. SDK maturity *(my knowledge: official Python and TypeScript SDKs lead; C#, Java and others exist. Verify before committing)*.
  3. Deployment shape: local subprocess over stdio vs. a remote HTTP service.
  4. Who maintains it afterward: team skills beat personal fondness.
- Clojure is plausible via Java interop or a hand-rolled JSON-RPC loop, but that is a learning project, not a work choice.

## Hypothesis 16
A small **read-only MCP server** over something Larry already has (e.g. RPA's REST `7047` or the `_laj/` notes) would be a better capstone than another consumer, because it exercises the part the course just taught. Predict first: time to a working `tools/list` + one tool, and whether the same job would have been fine as a plain CLI script plus a slash command. If the CLI wins, MCP earns its keep only when **other people or agents** need the same capability.

## Open
- ~~Does the course cover resources and prompts in code, or only tools?~~ Larry confirmed 2026-12-15: it covered all three (tools, resources, prompts).
- Candidate target for hypothesis 16, if he wants to run it.
