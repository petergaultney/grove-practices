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

Your brief says which task you hold: the PR's own task, taken from its author, or a task of your own because none covered the PR. What you do with it, and which Status you set, depends on who wrote the PR.

- **One of the user's lemons wrote the PR** (your parent, or a lemon your parent started): never set `approve`. The user doesn't approve their own lemons' PRs through you. Once your verdict is written, hand the task to the author (`lemonaid task assign TASK_ID --to AUTHOR --reason TEXT`) and set no Status, since the author acts next.
- **A teammate wrote the PR:** keep the task, and never hand it to your parent. Set `approve` once the PR is clear. Once the maintainer's approving review is on the PR, `approve` is stale: set `merge`. Close the task when the PR merges or closes.
- **Your findings are not yet with the author:** while drafts of them await the user's approval, set `blocked`, never `outside`. Set `outside` only once the author has them, for as long as you wait for the author's changes.

If you can't tell who wrote the PR, read your parent's brief and its `## PRs` table, or run `gh pr view <n> --json author`. If it's still unclear, ask your parent before setting a Status.
