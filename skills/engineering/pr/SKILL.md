---
name: pr
description: "Use when writing a PR body."
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

The PR body is the summary of the change. Write it in this order, with no preamble and no headings it doesn't need:

```markdown
<The problem, in a sentence or two.>

<How you fixed it.>

<Evidence that it works.>

Closes #<n>

<model> · <harness>
```

- **Problem:** what was wrong or missing, in the user's domain language (`GLOSSARY.md` when there is one). Not the diff.
- **Fix:** the approach and the decision a reviewer needs to know. Use a small sketch (a diff of a tree, a call tree, pseudocode) only when it says it faster than a sentence. Don't list files, commits or every change.
- **Evidence:** a before and an after. Visible changes get before/after images; motion or timing gets a short video. Other changes get the exact test that failed before and passes now, or the output that changed. "Tests pass" alone is a claim. Upload images and videos to GitHub; never commit PR-only assets.
- **One-way door:** when a revert can't undo the change (a data or format migration, a deletion, something sent or published), say so in one line and what it takes to recover. Otherwise say nothing about risk.
- **Closes:** one line per issue the PR closes; `Refs #<n>` for related issues it doesn't close.
- **Last line:** the model and harness that did the work, for example `Claude Opus 5.5 · Claude Code`.

<!-- fork: z-stack evidence policy -->
When the repository has `docs/agents/z-stack.md`, the evidence comes from Z-Stack: read that policy, then call the Skill tool with `z-stack:pr-evidence` and put its section in the evidence slot. Evidence holds real before and after results when the body is written, and names anything that couldn't be captured or measured, with the reason. When the Z-Stack skills aren't installed, follow the policy's manual steps and say so.
