# pr

`pr` defines the shape of a pull request body. It is a format reference, not a workflow: it does not push a branch, open the PR, or decide what goes into it.

The body is the summary of the change: the problem in a sentence or two, how it was fixed, evidence that it works, the issues it closes, and the model and harness that wrote it. Anything a reviewer can read in the diff stays out.

## When to reach for it

The agent reaches for it whenever it writes a PR body. Ask for a rewrite after a large change under review; the body is written at one point in time.

## Evidence

Show a before and an after. Visible changes get images, motion gets a short video, and anything else gets the exact test that failed before and passes now, or the output that changed. "Tests are green" on its own is a claim.

## Risk

There is no standing risk section. A change a revert can't undo (a migration, a deletion, something sent or published) gets one line saying so and how to recover. Write down the changes your repo always treats as one-way where the agent will read them.

## Does it work with Z-Stack? (this fork)

In a repository with `docs/agents/z-stack.md`, the evidence is written by `z-stack:pr-evidence`: real before and after screenshots, charts from repeated measurements, or executed test output, pinned to the evidence commit. Without that file the skill behaves as described above.

## Differences from upstream

Upstream's template has three sections: a visual Summary, Evidence, and Merge Danger (one-way or two-way door, plus blast radius). This fork replaces them with a short prose body, keeps the Summary's visuals as an optional reference for the fix, keeps the before-and-after evidence rule, and keeps only the one-way door from Merge Danger.
