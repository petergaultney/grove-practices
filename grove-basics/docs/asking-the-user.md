---
package: grove
load-when:
  - command: '\blemonaid brief (ask|bullet|status)\b'
reminder: A choice or text to approve is a section in your decisions doc, however short, and any other question the user can answer in a line is a `lemonaid brief ask` thread. Needs points to each. A PR ready to merge is a Status, never a question.
---

# Asking the user

Chat scrolls away, and the user may be following a dozen lemons. So every question for the user lives in your brief or a doc it links, where they can answer it whenever they get to it.

- **Every question for the user, one asked in chat included, goes in your brief or a doc it links,** with a bullet under `### Needs <user>` pointing to it. Your Status is `blocked`, or `alert` if harm grows while it waits.
  - **A choice between options, or text for the user to approve,** is a section in your brief's decisions doc, however short the answer, since checkboxes keep it on record outside the brief. The Needs bullet links straight to that section.
  - **Any other question the user can answer in a line** is a thread in your brief. `lemonaid brief ask --self -` starts it and adds the Needs bullet, and the packaged `brief` skill says how to reply.
  - **Any longer question** is a decisions-doc section too, since it would crowd the brief.
- **Each question has one owner.** A question about a child's work is the child's, even when the parent will act on the answer: the child puts it in its own Needs and sets the Status. The parent, and any other lemon waiting on the same answer, names it under `### Waiting on` and sets no Status of its own, so the user sees the question once.
- **One decisions doc per brief,** created at your first question that needs one, never before. Give it a first line linking your brief, and list it first under `### Docs`, watching all edits, so that a checked box or a comment wakes you.
- **A decisions-doc section per question:**
  - The heading is the question, in letters, digits and spaces only, so a link to it lands.
  - One to three sentences of context follow, for a reader who saw none of your session.
  - Then the options, as checkboxes, recommended first. Each says what you will do if the user picks it, with the reason in the same sentence.
- **A question about a doc the user is already reading goes in that doc,** next to the reasoning, and the Needs bullet links there.
- **Answered sections stay.** Once the user checks a box or answers in chat, add one line under the options saying what you did, starting with a bold **Done**, **Answered** or **Decided**. If they answered in chat, check the box and quote them. Never delete or rewrite a section.
- **A choice the user might question later,** such as not cleaning up a child or not following an instruction, gets a section of its own ending "No answer needed:", what you chose and why.
- **A PR ready to merge is the `merge` Status, never a question.** Anything the user should know before merging goes in `## Now` or the PR description.
- **Asking the user to approve text you drafted means showing them the drafts,** each with its own approval checkbox. The draft-for-approval bundle in this repo has the format.
