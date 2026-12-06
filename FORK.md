# About this fork

This is a fork of [mattpocock/skills](https://github.com/mattpocock/skills), MIT licensed (see [LICENSE](LICENSE)). Upstream history, credits and attribution are kept.

The fork adds opt-in hooks to [Z-Stack](https://github.com/TrainerX493/z-stack) (a fork of [duolahypercho/z-stack](https://github.com/duolahypercho/z-stack)) for proof-first evidence. A hook acts only in a repository that has an evidence policy at `docs/agents/z-stack.md`. Without that file, every skill behaves as upstream does, so unrelated projects are unaffected.

## What the fork changes

Each hook is marked `<!-- fork: z-stack evidence policy -->` in its SKILL.md, and each skill's docs page has a "Does it work with Z-Stack?" entry.

| Skill | Hook |
|---|---|
| `pr` | Rewritten as a short body: problem, fix, evidence, `Closes #n`, then the model and harness. Upstream's Summary visuals move to an optional `visuals.md`. Merge Danger is reduced to one line for changes a revert can't undo. Evidence comes from `z-stack:pr-evidence` where the project policy exists. |
| `to-spec` | An open layout or interaction choice gets a `z-stack:ui-demo` pick before the spec publishes; the spec names its evidence. |
| `to-tickets` | Acceptance criteria name each slice's evidence and capture conditions; an open UI choice becomes a blocking ticket. |
| `implement` | Capture the before state, record evidence after fixes, get the repository's independent review and reinspection, leave the ticket open. |
| `implement-spec` | Independent review per ticket before merging, no placeholder evidence in draft PRs, ready only once evidence and reviews are in. |
| `code-review` | The Spec sub-agent checks evidence against the acceptance criteria and runs checks itself; it never replaces a required independent review. |
| `prototype` | A choice between UI designs goes to `z-stack:ui-demo`. |

The rules themselves (evidence kinds, review gates, publishing) live in each project's `docs/agents/z-stack.md`, so the hooks stay short and project-neutral. `ask-matt` is unchanged: the hooks don't change how skills fit the flows.

## Install

The skills are installed with [skills.sh](https://skills.sh) from this fork:

```sh
npx skills add TrainerX493/skills -g -a claude-code -a codex -y --skill <name> [--skill <name> ...]
```

Name at least two agents. With two or more, skills.sh keeps one canonical copy in `~/.agents/skills` and links each agent to it; with only `claude-code` it copies straight into `~/.claude/skills` and leaves the canonical copies stale.

## Update from upstream

```sh
cd ~/Projects/skills
git fetch upstream
git switch main && git merge upstream/main    # resolve conflicts around the hooks
git push origin main
```

The fork's `main` is upstream plus the hooks; `upstream/main` is the pristine upstream. Then reinstall the same skill list from the fork (or `npx skills update -g`). The `upstream` remote is fetch-only (its push URL is disabled). Never push to it.
