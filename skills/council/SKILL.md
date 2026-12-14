---
name: council
description: Use when the user asks for Council or Council N. Three reviewers participate. N sets the minimum score out of 10 for each reviewer.
---

# Council

## Score threshold

Use three reviewers per round, one per provider. In `Council N`, N always
sets the minimum score for each reviewer. Never use N as a reviewer count
or multiply reviewers by review category.

- `Council` has no numeric minimum.
- `Council 9` requires all three reviewers to give at least 9/10 each.
- `Council 10` requires all three reviewers to give 10/10 each.

Apply the threshold to each required score for the same revision. Never
average scores. An approval with a lower score or no score does not meet
the threshold. For example, 10, 10 and 8.5 fail `Council 9`.

If a score falls short, address valid findings and request a fresh round
on the updated revision. If meeting the threshold would require unnecessary
changes, stop and report the unmet threshold and the reason.

## Review workflow

Before an audit, address outstanding PR comments, fix known issues, and run
relevant checks. Give council the updated implementation; do not defer known
fixes until reviews return. If the user wants to discard the implementation
and explore new ideas, skip fixes to code being replaced.

Bring in three delegates to help with the user's request, usually for review
or feedback. In T3 Code, read [models](~/.agents/skills/models/SKILL.md)
first. Use the rows marked `yes` under Council by default, one per provider.
Use the listed model IDs and pinned reasoning levels. If the user names
members, check them against the allowlist and flag any conflict before launch.
Outside T3 Code, use the user's named members or the latest flagship from
each of three different providers at high reasoning effort.

In T3 Code, use `orchestrator_capabilities` to resolve the models, then
`delegate_task` to start one delegate per model in parallel. Elsewhere, use
the harness's subagent tools. If you cannot reach three providers, or a named
member is unavailable, report it instead of substituting.

Give each delegate the request and relevant context. For review or feedback,
keep their work read-only. Collect their responses and summarize the useful
findings, disagreements, and recommended next steps.

Do not wait idle. When a result arrives, check its findings against the code
at once and decide what to fix while the other delegates run. Do not edit
files while a delegate still reviews the same checkout. If the user's
instructions mark a delegate as non-blocking, do not wait for it; treat a
late result as feedback and do not record its score.

For a code review, ask each delegate for a score out of 10.
Tell code-review delegates not to deduct points for missing permanent tests on
narrow fixes, UI polish, or exotic edges when the author provides verification
proof, and to flag low-value or redundant new tests in the diff.
Count each full review pass as one round.
A fresh review after fixes starts a new round.

If the work ends in a pull request, put the results in the PR description.
Put this section before the model and harness line at the end:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Opus 5.5 | 7/10 | 9/10 |
| GPT-6.3 Astra | 8/10 | 10/10 |
| Gemini 4 Neon | 7/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Do not invent one.
If the PR is open, edit the description. Do not post a comment for this.
If there is no PR, put the same results in the final reply only.

After applying recommendations you agree with, request a fresh review.
Report success only when all required reviewers are satisfied and any
requested score threshold is met.

Do not let repeated reviews result in scope creep. It is your job to fight to
keep scope limited. Never add tests or extract helpers solely to satisfy
optional nits or chase a higher score once real bugs are fixed.
