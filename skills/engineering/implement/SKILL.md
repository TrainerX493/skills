---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review all commits made in this session. Commit any fixes on top.

<!-- fork: z-stack evidence policy -->
When the repository has `docs/agents/z-stack.md`, read it before starting and add these checkpoints:

1. Before writing code, note the evidence the ticket asks for. For a visible change, capture the before state.
2. After the code-review fixes are committed, call the Skill tool with `z-stack:evidence` for a visible change, or record the executed evidence (tests, traces, measurements) for any other change.
3. Get the independent review the repository requires, as its policy describes. After corrections, recapture the evidence they affect and get the reinspection.
4. Leave the ticket open. It closes through the repository's integration process.
