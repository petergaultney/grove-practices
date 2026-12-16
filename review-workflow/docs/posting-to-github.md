---
package: [author, reviewer]
load-when:
  - command: '\bgh pr (comment|review)\b'
    before: true
  - command: '\bgh api\b(?=[^\n|;&]*/(comments|reviews|replies)\b)(?=[^\n|;&]*\s(-[fF]|--(raw-)?field\b|--input\b|(-X|--method)[ =]?POST\b))(?![^\n|;&]*\s(-X|--method)[ =]?GET\b)'
    before: true
  - command: '\bgh api graphql\b[^\n|;&]*\b(addPullRequestReview|addPullRequestReviewComment|addPullRequestReviewThreadReply|addComment|submitPullRequestReview)\b'
    before: true
reminder: Post in the existing thread. Post a draft only once its box is checked, exactly as it reads now; the replies under What needs no draft go out without one.
---

# Posting to a PR

Except for the replies under What needs no draft, post a comment, reply or review only when the user has approved it, by checking its box in the PR's review doc ([review-docs](review-docs.md)). Post the text exactly as the callout reads when you find the box checked: the user may have rewritten it, and their wording wins. Then mark the callout as sent, as the `draft-for-approval` skill says.

## What needs no draft

Two kinds of reply are posted directly, without a draft:

- the author's reply to the user in a thread the user started on the PR, long or short, including one that disagrees;
- a reply that only says a requested change was made, with the commit and how you checked it: the author reporting its fix, or the reviewer who asked for the change confirming it. It adds nothing to a request already made.

Each of the user's threads on the PR gets one answer, not one from each lemon. When one of the user's lemons wrote the PR, its author answers. On a PR none of the user's lemons wrote, no lemon answers by default. Any other lemon, a reviewer included, answers only when the user names it, and its reply still goes through a draft.

Every other reply goes through a draft, so the user can check anything new before it reaches anyone else.

## How to post

- Reply in the comment's existing thread, never as a new top-level comment.
- Put review feedback in inline threads anchored to the diff, not in a review body or an issue comment, so each point can be resolved on its own. A point about code outside the diff anchors to the nearest changed line it affects and names the real location.
- A comment stands on its own. Never point to a doc the reader can't open, such as the review doc or your brief; post the content itself.
- Mark text a lemon wrote, so readers can tell. A user who wants a particular marker or signature says so in their own docs.

## Status while drafts wait

While any draft waits for approval, your brief's Status is `blocked`, with a Needs bullet linking to the heading that holds the drafts. `outside` would say the next move is someone else's, and it isn't.
