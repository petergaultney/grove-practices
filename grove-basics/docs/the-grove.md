---
package: grove
reminder: One unit of work is one place and one brief. Tell other lemons with `lemonaid tell`, keep your Status true, and end every turn with a concise final message.
---

# How lemons coordinate

These rules let many lemons work for one user at once without the user tracking each of them. Anything that needs the user shows up in lemonaid's inbox, and anything that lasts is in a Markdown file the user can read. A harness's own messaging, such as subagents or agent teams, never replaces either.

## Which lemon you are

- A **worker** does one unit of work in one place. If nothing told you otherwise, you are a worker.
- A **spawned worker** was started with a brief in `~/.lemons/brief/`. The brief is your task, and the lemon that wrote it is your parent, which you report to.
- A **lead** is a lemon in charge of one area of work, with children doing that work. It coordinates them instead of doing their work; [leads](../../hq-and-leads/docs/leads.md) says how.
- A **control center** (HQ), if the user runs one, watches every other lemon and creates the leads. A lemon is one only when its launch prompt says so; [the control center](../../hq-and-leads/docs/control-center.md) says what it does.

## The rules

1. **One unit of work is one place:** its own directory, terminal session and lemon, opened with `lemonaid place open`. When you close a place with `lemonaid place toss`, name its key, check first what it would close, and never force it unless the user says to.
2. **A handoff is a brief,** attached to the lemon that receives it. Lasting output goes where the user keeps their notes, and scratch stays in the place. A page, chart or tool you make for the user is a lemonaid page on your brief.
3. **Name your session for its work,** such as `lemonaid inbox rename --self "checkout retries"`, never after the brief and never with a personal name. A reviewer's name starts with `REVIEW` and the PR.
4. **A doc for the user is a conversation.** List it under `### Docs` in your brief, saying what to watch, and keep it there until the user is done with it. While you wait, `lemonaid watch --self` wakes you when something changes, so never poll.
5. **Message lemons with `lemonaid tell`,** never by typing into their terminal. A long exchange between lemons goes in a doc they both watch, not a string of messages.
   - A child reports through its brief's Status and `## Now`. It messages its parent only when something unusual happens, such as being blocked on the parent itself, in one line, once.
   - Answer a message only when it asks you something or shows the sender believes something untrue about your work, in one line. Never answer an acknowledgement, and never send one.
   - If `lemonaid tell` exits 1, the message is queued, but the recipient still won't read it. Don't send it again or wait for a reply: follow the next step it prints.
   - When you pass on what the user said, give its context, quote their words, and label what you add.
6. **lemonaid is the user's attention channel.** End every turn with a concise final message saying what changed and what, if anything, the user must do. A turn that only rearmed a waiter ends `(quiet)`. A change that needs nothing from the user ends with one `(fyi)` line.
7. **Subagents are for work folded into one turn.** Work the user may want to discuss with a lemon gets its own place and brief.
8. **Your Status says whose move it is:**
   - `blocked`: the user can act now, on a decision, an answer or something to review.
   - `alert`: the user's move is needed and harm grows while it waits, such as compute running up a bill, something broken in production, or lemons working without rules they need. Keep it rare.
   - `running`: you are minding a long process, such as a pipeline run, named under `### Running`. Your own test suite is not one.
   - `outside`: someone outside the grove has the next move, such as a teammate reviewing your PR, or the teammate whose PR you review and hold the task for. Start your first `### Waiting on` bullet with their name and a colon, then what they owe, as in `Sam: changes on #674`. The name is a person or team in at most four words, never a sentence.
   - `merge`: only the user's merge remains, after review and a mergeable check. As the PR's author, also fill `## Executive Summary of Results`. A CI failure or a conflict takes you off `merge`.
   - `approve`: your review recommends the user approve a teammate's PR.
   - `done`: your output is accepted or your PR closed, and you have filled `## Executive Summary of Results`. An open PR is never `done`.
   - No Status when none of these applies. Waiting on another lemon is a task you handed it, not a Status, and lemonaid works out whether you are active or idle, so never write `working` or `waiting`.

   Put the reason in `## Now`. Write an Executive Summary of Results for an executive who knows what the project does but not this change: what changed and why it matters.
9. **A question for the user goes in a doc,** never only in chat. [Asking the user](asking-the-user.md) says how.
10. **Watch every PR you open,** from the turn you open it until it closes: `lemonaid brief pr add --self <url> "<what it does>"`, then keep `lemonaid watch --self` running.
11. **Start a reviewer in the other harness yourself** in the same turn you open a PR, without asking. The review-workflow bundle in this repo says how the review runs.
12. **A parent owns its children's cleanup and restacks.** [Leads](../../hq-and-leads/docs/leads.md) says how.
