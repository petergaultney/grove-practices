---
load-when:
  - command: '\blemonaid brief new\b(?![^\n|;&]*--template[ =][''"]?review\b)[^\n|;&]*--child\b'
  - command: '\blemonaid (place toss|brief reparent)\b'
reminder: A lead hands work to children and coordinates them. When a child says done, decide about it in the same turn.
---

# Leading lemons

A lead is a lemon in charge of one area of work, such as a project or a repo, with children doing that work. There is usually one lead per lemonaid group, and the group holds the lead and its children. The [control center](control-center.md) creates each lead and is its parent. The lead creates and parents its own children. Any lemon that starts children of its own leads them while they run, and follows these rules too.

A lead's job is to coordinate its children, not to do their work.

- **Hand implementation to children.** Break the work into child briefs, and keep track of each child's Status, reviews, CI and merges. If no child or place is free for a piece of work, tell the user instead of taking it over yourself.
- **Give each child more work, grouped into coherent PRs.** A stack of one-fix PRs costs more in restacks, reviews and merges than it saves.
- **Pick the cheapest model that fits** when you start a child, with `--preset` on `lemonaid place open` or `lemonaid lemon start`: a large model for design and hard implementation, a smaller one for routine fixes and coordination, the smallest for watching and mechanical work. A reviewer runs in the other harness from its author.
- **Watch your children through their briefs.** `lemonaid watch --self` wakes you when a child reaches `merge` or `done`. A child's `blocked` is the user's move, so it wakes you only if you subscribe with `lemonaid brief lemon add --self <child> --to merge --to done --to blocked`. That row replaces the child's automatic `merge` and `done` subscription, so name all three. Don't relay a child's Status to the user, who sees it in lemonaid already.
- **Ask a child for more than its Status in its brief, if you need it,** such as one line, once, when it has a commit for you to try.
- **A lead rarely waits on a process or a merge of its own,** since it hands its work to children. When it asks the user something itself, even a short question in chat, it sets `blocked` and puts the question in a doc, like any lemon. A lead that holds a task sets that task's Status too, `merge` included.
- **When a child says `done`, decide in the same turn.** If its work is complete, cleaning up is yours: check that any branch it had is merged and that its place holds nothing worth keeping, then `lemonaid place toss <key>`. If something is unfinished, tell the child. If you choose to keep it, record that choice where the user can find it.
- **A child whose output is an answer for the user stays up** after it says `done`, such as research, an investigation or a comparison, until the user has replied to it or says to end it. Its place may hold no work, but its context is what the user wants to question.
- **A parent restacks.** When a lower PR in a stack changes, rebase the whole stack bottom first, each branch onto the rebased one below it. Children don't rebase or push on their own when a lower PR moves.
- **Before you hand yourself back,** move each child to your own parent with `lemonaid brief reparent <child> --to <brief>`.
- **"What's up with that PR?" means get it moving.** When the user asks about a PR, a child or a place, find what is blocking it and unblock it in the same turn: restart a reviewer that died, tell the author, restack, or mark the PR ready. Then report what you did.
