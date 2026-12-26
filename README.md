# tstack

pokactx's fork of [t3dotgg/tstack](https://github.com/t3dotgg/tstack), adjusted
for use in Claude Code alone, without T3 Code or Codex.

The agent skills I use every day, cleaned up so anyone can use them. They work
in Claude Code and Codex. Some use [T3 Code](https://github.com/pingdotgg/t3code)
features when they are available and fall back to native tools when they are
not.

## Skills

| Skill | Say | What it does |
|---|---|---|
| `full-send` | "full send" | Takes a change to a merged PR with nobody watching: proves it, reviews it, files it, babysits it, merges it. |
| `full-stop` | "full stop" | Proves and reviews a change, files the PR, and babysits it until it is ready for you to merge. Never merges. |
| `council` | "council" | Gets review from three models from different providers, and loops until they agree. |
| `sol-loop` | "sol loop" | Reviews a change with GPT Sol in a loop until both agents agree. |
| `file-pr` | "file a PR" | Files a short PR that leads with the problem, not an inventory of changes. |
| `takeover` | "take over" | Finishes someone else's PR, branch, or agent thread, and keeps their credit. |
| `babysit-pr` | "babysit" | Watches a PR through CI and review bots, and fixes the real findings. |
| `modernize` | "modernize" | Rebases an old PR and decides if it should still exist. |
| `catch-up` | "catch up" | Gets you back into an old thread: drops and cleans up obsolete work, or modernizes it and summarizes where it stands. |
| `leaving-pr-comments` | (automatic) | Formats comments that an agent posts on your behalf. |

Some skills call others. Install the ones they need too:

- `full-send` and `full-stop` use `babysit-pr`. `full-stop` also runs the
  built-in `/code-review`.
- `takeover` uses `modernize`, `file-pr`, `babysit-pr`, and `leaving-pr-comments`.
- `file-pr` uses `babysit-pr` and `leaving-pr-comments`.
- `catch-up` uses `modernize` and `leaving-pr-comments`.
- `babysit-pr` and `modernize` use `leaving-pr-comments`.

## Install

```bash
git clone https://github.com/pokactx/tstack ~/projects/tstack
cd ~/projects/tstack
for s in skills/*/; do
  s=$(basename "$s")
  case "$s" in full-send|sol-loop|council) continue ;; esac
  ln -s "$PWD/skills/$s" ~/.claude/skills/
done
```

The links make `git pull` update the installed skills. Three skills are left
out: `full-send` merges without asking, and `sol-loop` and `council` need models
from other providers. For reviews, use Claude Code's built-in `/code-review`.

## Review rules

These skills hold the workflow. Put what a review should flag or skip in a
`REVIEW.md` at the root of each project. `/code-review` reads the copy on the
remote default branch, so a change takes effect after it is merged and fetched.

## Update from upstream

```bash
git remote add upstream https://github.com/t3dotgg/tstack   # once
git fetch upstream
git switch -c sync-upstream origin/main
git merge upstream/main
```

Then push the branch and open a PR with `--repo pokactx/tstack`. Without it, `gh`
may target the original repository.

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`).
- `python3` for `babysit-pr`'s `pr-wait` script.

## Make them yours

These are starting points. Edit them. Put personal settings, like which models
sit on your council, in your `CLAUDE.md` or `AGENTS.md`, so you can update the
skills without losing them.

## License

[MIT](LICENSE)
