---
name: draft-for-approval
description: Use before sending a short piece of text outward on the user's behalf, such as a PR comment or reply, a chat message, an email, or a note to a teammate. Not for whole documents, or for replies your user's rules say need no draft. Draft the text in a Markdown file with an approval checkbox, and send only what the user has checked.
---

# Draft for approval

Anything you send to a person on the user's behalf, the user should understand first. So each piece of outbound text is drafted in a Markdown file, with the context needed to judge it and an empty approval checkbox. The user checks the box, and you send only what is checked.

Some replies need no draft, such as a PR reply that only says a requested change was made. Send those directly: for a PR, the review-workflow bundle's `posting-to-github.md` lists them, and your user's docs may name others.

This is for pieces of text sent one at a time. A whole document the user reviews goes through comments or edits to that document instead.

## The draft file

One file per conversation or topic, holding later rounds too. Your user's docs or your brief may say where; a PR's drafts go in its review doc.

Each draft sits under a heading that says what it answers, with the context a reader needs to judge it without opening the original: who said what, where, and what you think. Then the draft itself, in a callout:

```markdown
> [!todo] DRAFT <n> of <m>: <topic> (status: draft, awaiting <the user>)
> - [ ] Approve and send this draft, including any edits made to it at the time of approval
>
> <Where it will go: a link to the thread, the channel, the recipient.>
>
> <The exact text to send.>
```

- The checkbox is the first line inside the callout. Most Markdown renderers can't show a checkbox in a callout's title line.
- Every line of the callout, blank ones included, starts with `>`.
- The draft is the exact text you would send, not a summary of it.

## The workflow

1. Write the file, with the context and a draft for each item. Send nothing.
2. Tell the user where the file is, and stop.
3. When the user checks a box or asks you to continue, re-read the file first. For each draft:
   - **Box checked:** send the text exactly as it reads in the callout now, never from memory of your own draft. The user may have rewritten it in place, and their wording wins. The checked box approves sending it, not only its wording. Then retitle the callout `> [!success] <n> of <m>: <topic> (status: sent)`.
   - **Box unchecked, with a comment on it:** revise the draft, keep its status `draft`, and ask again.
   - **Box unchecked, nothing else:** don't send it.
4. Later rounds go in the same file, under new headings.

Mark text a lemon wrote so its reader can tell, in whatever form your user's docs give. If the user removed that marker while editing a draft, send it without.

## Example

A drafted PR reply, not yet approved:

```markdown
> [!todo] DRAFT 1 of 2: cache key includes timestamp (status: draft, awaiting Sam)
> - [ ] Approve and send this draft, including any edits made to it at the time of approval
>
> Thread: https://github.com/example-org/example-repo/pull/123#discussion_r1000001
>
> Good catch. The timestamp makes every run write a new cache entry, so nothing is ever reused. I removed it from the key in a1b2c3d, and the cache test now asserts that two runs share one entry.
```

The same draft after Sam changed one word and checked the box, once it was sent:

```markdown
> [!success] 1 of 2: cache key includes timestamp (status: sent)
> - [x] Approve and send this draft, including any edits made to it at the time of approval
>
> Thread: https://github.com/example-org/example-repo/pull/123#discussion_r1000001
>
> Good catch. The timestamp made every run write a new cache entry, so nothing was ever reused. I removed it from the key in a1b2c3d, and the cache test now asserts that two runs share one entry.
```
