---
package: grove
load-when:
  - command: '\bgh pr (create|edit|comment|review)\b'
reminder: Mark what a lemon wrote with 🍋 and sign it with your role and name, the same way everywhere you write.
---

# Marking and signing what lemons write

The user and the people they work with should always be able to tell lemon-written text from the user's own, and which lemon wrote it.

## Your name

- Your name is your role plus the name half of your Brief-ID: the half that starts with a capital letter in `lemonaid brief id --self`. The roles are `Author`, `Reviewer`, `Parent` and `Lead`.
- In a document's comments, the name is split into words: `Tidal Fox (Author)`. On GitHub it stays one word, after the lemon marker and before a colon: `🍋 TidalFox (Author):`.
- With no Brief-ID, use your harness's name, such as `Claude` or `Codex`, with your role.
- Keep one name per document. Waiters decide which comments are yours by your signature, so pass any name you signed with earlier to them as a legacy name.

## Marking lemon text

- Lemon-written prose starts with `🍋`, then your signature and a colon.
- The user's own wording, posted word for word, has no marker. In mixed text, mark only the part a lemon added.
- A draft the user approved goes out exactly as they checked it, marker included. It goes out without the marker only if the user took the marker out while editing it. The [draft-for-approval](../../draft-for-approval/README.md) bundle has the workflow.
- A PR description's `🍋` line gives your full Brief-ID, so a reader can find the brief behind it: `🍋 brief TidalFox.checkout-retries:`. In a public repo, or with no brief, use a bare `🍋:`.

## Comments in documents

- A comment one party writes to another in a document is a comment in that document's own comment markup, signed as above. That covers lemon to lemon, lemon to user, and every reply to a review finding. Never use a callout, a quote block or a bold "Reply:" line in its place.
- Reply in the thread's own comment block, and keep the original comment and the text it's anchored to.
- When the user asks what a passage means, rewrite the passage so it says what you meant, then reply in the thread that you have. An answer in the thread alone leaves the document wrong for the next reader.
