# tstack

The agent skills I use every day, cleaned up so anyone can use them. They work
in Claude Code and Codex. Some use [T3 Code](https://github.com/pingdotgg/t3code)
features when they are available and fall back to native tools when they are
not.

This fork keeps the shared installation on the `personal` branch. The original
[T-Stack repository](https://github.com/t3dotgg/tstack) is the upstream source.
Edits to the linked checkout take effect across all four skill directories.

## Skills

| Skill | Say | What it does |
|---|---|---|
| `full-send` | "full send" | Takes a change to a merged PR with nobody watching: proves it, reviews it, files it, babysits it, merges it. |
| `full-stop` | "full stop" | Same as `full-send`, but stops when the PR is ready for you to merge. |
| `council` | "council" | Runs three reviewers. With `Council 9`, each reviewer must score at least 9/10. |
| `sol-loop` | "sol loop" | Reviews a change with GPT Sol in a loop until both agents agree. |
| `file-pr` | "file a PR" | Files a short PR that leads with the problem, not an inventory of changes. |
| `takeover` | "take over" | Finishes someone else's PR, branch, or agent thread, and keeps their credit. |
| `babysit-pr` | "babysit" | Watches a PR through CI and review bots, and fixes the real findings. |
| `modernize` | "modernize" | Rebases an old PR and decides if it should still exist. |
| `catch-up` | "catch up" | Gets you back into an old thread: drops and cleans up obsolete work, or modernizes it and summarizes where it stands. |
| `leaving-pr-comments` | (automatic) | Formats comments that an agent posts on your behalf. |

Some skills call others. Install the ones they need too:

- `full-send` uses `file-pr` and `babysit-pr`. It uses Council for all review rounds when requested or already active, and `sol-loop` otherwise.
- `full-stop` uses `full-send`.
- `takeover` uses `modernize`, `file-pr`, `babysit-pr`, and `leaving-pr-comments`.
- `file-pr`, `babysit-pr`, `modernize`, and `catch-up` use `leaving-pr-comments`.

## Install

For a fresh installation, link the skill directories from one checkout.
Existing entries are left untouched. Back up any local edits and reconcile
them before replacing an existing installation.

```bash
git clone --branch personal https://github.com/Dinervc/tstack.git "$HOME/Projects/tstack"
for root in "$HOME/.agents/skills" "$HOME/.codex/skills" "$HOME/.claude/skills" "$HOME/.gemini/config/skills"; do
  mkdir -p "$root"
  for skill in "$HOME/Projects/tstack/skills/"*; do
    target="$root/${skill##*/}"
    if [ ! -e "$target" ] && [ ! -L "$target" ]; then
      ln -s "$skill" "$target"
    fi
  done
done
```

Keep this checkout on `personal`. Switching branches changes what all linked
providers load. In T3 Code, Council reads the separate model allowlist at
`~/.agents/skills/models/SKILL.md`.

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`).
- `python3` for `babysit-pr`'s `pr-wait` script.
- `council` and `sol-loop` need subagents on other providers' models. T3 Code
  does this with `delegate_task`. Otherwise you need a harness that can run
  those models.

## Make them yours

These are starting points. Edit them. Put personal settings, like which models
sit on your council, in your `CLAUDE.md` or `AGENTS.md`, so you can update the
skills without losing them.

## License

[MIT](LICENSE)
