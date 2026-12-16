---
package: [author, reviewer]
reminder: Every comment you might post on a PR is first a draft in the PR's review doc, except the replies posting-to-github says need none.
---

# PR conversations go through a review doc

Any comment a lemon might post on a PR is discussed first in a local Markdown review doc, never in chat alone. That covers reviews of your own PRs and of other people's, and answers to a human reviewer. Nothing reaches GitHub until the user has read the draft in the doc and approved it, except the replies [posting-to-github](posting-to-github.md) says need no draft.

## Where it lives

One doc per PR, holding every later round too. Use the path your brief names. If it names none, ask where review docs go; don't invent a folder.

List the doc in your brief's `### Docs` with Watch `All edits`, so that a checked approval box (a body edit) wakes you as well as a comment does.

## Sections

A doc that holds both a lemon's review and a human reviewer's has two top-level sections, `## Lemon review (<name>)` and then `## Human review: <reviewer>`, with a one-line pointer to each under the title.

Under each review:

1. **PR context.** Link, title, author, head branch, the head commit you read, base branch, state (draft, ready, CI), and two to five sentences on what the PR does and why. A reader who opens the doc cold must not need the PR open to follow it.
2. **One block per thread**, in the reviewer's order:
   - **Summary:** who said it, where it is anchored (a link to the file and line), the point in plain words, and whether the thread is open, answered or resolved.
   - **Our read:** whether we agree, what we would change, and the evidence. A disagreement gives its reason here.
   - **Draft:** the exact text to post, in the approval callout the `draft-for-approval` skill defines. A reply that [posting-to-github](posting-to-github.md) says needs no draft gets no callout: post it, and link it here.
3. **Open questions.** Only what the user must decide before anything is posted.

Headings use full words (`## Findings`, `## Risks`), not codes like F1.

## Who owns it

The PR's author lemon owns the doc. Any other lemon that adds to it appends under its own signed heading and leaves the author's blocks alone.

When the user asks a question in the review doc, one lemon answers: the PR's author when one of the user's lemons wrote it, and otherwise the reviewer, unless the user names another.

## Keeping it true

- Re-read the doc before each revision; the user and the reviewer may have edited it.
- When the PR moves, update the PR context and any block whose anchor moved.
- Write for a reader who did not see the PR conversation: say what happens in plain terms before naming the mechanism.
- Link the PR for the diff; don't restate it.
