---
package: reviewer
reminder: "Review above the code first: the problem, the approach, how we know it's correct, and the risk."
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
