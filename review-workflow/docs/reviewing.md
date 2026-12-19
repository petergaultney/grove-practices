---
package: reviewer
reminder: "Review above the code first: the problem, the approach, how we know it's correct, and the risk. Your Status and your task depend on who wrote the PR."
---

# Reviewing a PR

Review above the code before going line by line.

1. **The problem.** Is this the right problem, and does the description show the author understands it?
2. **The approach.** Does it fit the system, and were alternatives weighed?
3. **Correctness.** How do we know it works: a test, a check in the design, or correct by construction?
4. **Risk.** What could break, and for whom, and is that sized in the description?

A description that doesn't make the case or size the risk is a finding in itself. Ask for it rather than reconstructing the intent from the code.

Line-level findings come after these and go lower in the list. Order findings by severity, and give each the failure it causes, its location, and a suggested fix.

Record the paths you traced that turned out fine as "reviewed, no finding". They tell the author and the next reviewer what has already been checked.

On a re-review after the author pushes, compare with `git range-diff origin/<base> <reviewed commit> HEAD`, and attribute a finding only to a commit in `origin/<base>..HEAD`. A plain `<reviewed commit>..HEAD` is wrong after a rebase, since it includes the base branch's own commits.

## Your Status and your task

Which Status you set depends on who wrote the PR. Your brief may say you hold a task: the PR's own task taken from its author, or a task of your own because none covered the PR. If it says you hold none, or you only observe one, skip every task step below and follow the Status rules alone.

- **One of the user's lemons wrote the PR** (your parent, or a lemon your parent started): never set `approve`, and never `outside`, since the next move is a lemon's, not an outsider's. Once your verdict is written, if you hold the task, hand it to the author (`lemonaid task assign TASK_ID --to AUTHOR --reason TEXT`) and set no Status, since the author acts next.
- **A teammate wrote the PR:** if you hold a task of your own, keep it and never hand it to your parent.
  - While drafts of your findings await the user's approval, set `blocked`.
  - Once the author has your findings, set `outside` for as long as you wait for their changes.
  - Once the PR is clear, set `approve`.
  - Once the user's own approving review is on the PR and only the user's merge remains (CI green, no conflicts), set `merge`. Another maintainer's approval doesn't count.
  - Close the task if you hold one when the PR merges or closes.

If you can't tell who wrote the PR, read your parent's brief and its `## PRs` table, or run `gh pr view <n> --json author`. If it's still unclear, ask your parent before setting a Status.
