---
package: author
load-when:
  - command: '\bgh pr (create|ready)\b'
  - command: '^git push\b'
reminder: Open every PR as a draft, and mark it ready once its reviewer has no open findings, without waiting for CI.
---

# Opening a PR

- **Push your branch and open its PR yourself.** A lemon assigned to implement something doesn't ask the user for permission to push its feature branch or open the PR: both are part of the task.
- **Open every PR as a draft.** A request to open a draft PR describes how it starts, not an instruction to keep it a draft.
- **Mark it ready (`gh pr ready <n>`) once its reviewer has no open findings.** Don't wait for CI to pass: the user can see CI, and a ready PR with a red check shows the failure. The same holds for a PR stacked on another PR's branch, since "ready" tells the user that its author and reviewer are done working.
- **When you list PRs for the user,** say which ones their reviewer has cleared, and what CI is doing on each.
- **The description reports what you checked,** such as the tests you ran and what a manual check showed. Don't add notes saying what you didn't run.
- **A direct @mention of the user,** in a comment on a PR you watch, goes first under `### Needs` in your brief, with a link to it, instead of waiting in the ordinary review flow.
