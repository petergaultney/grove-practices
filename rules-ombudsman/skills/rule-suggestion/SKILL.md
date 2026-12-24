---
name: rule-suggestion
description: Use when your user tells you how lemons should work, or corrects how you work; or when you notice a rule for lemons that is missing, unclear or contradicted. Write one short file in the rule-suggestions folder with their exact words, the rule you suggest and your transcript, then go on with your work.
---

# Rule suggestion

The rules ombudsman reviews suggestions for your user's lemon docs in batches. It checks each one against your transcript and the doc that owns the rule, merges duplicates, and writes the rule, or brings your user the exact text when the doc reaches every lemon. Your part is one short file.

This is for a rule that isn't written down, or is written wrong. If you broke a rule that is written down, use the `rule-violation` skill instead. A peer lemon's one-off mistake gets a `lemonaid tell` to that lemon, not a suggestion.

## 1. Check that it isn't written down already

Search your user's lemon docs for it:

```bash
rg -n -i "<a few words from the rule>" <your user's lemon docs>
```

- **One doc says it, and none says otherwise:** follow that doc and don't file anything. If you broke it, report that with the `rule-violation` skill.
- **Docs disagree:** file the suggestion, and quote each passage with its file under **What happened**.
- **No doc says it:** file the suggestion, and note the doc the rule would go in, or "not sure".

## 2. Write one file per suggestion

Put it in your user's rule-suggestions folder: the one this skill's overlay names, or `~/.lemons/rule-suggestions/` if it names none. Create the folder if it's missing. Name the file `<YYYY-MM-DD>-<your name>-<a few words>.md`, where your name is the half of `lemonaid brief id --self` that starts with a capital letter, or your harness name if you have no brief.

```markdown
# <the rule in a few words>

**My user said** (<date>, while <what you were doing>):
> <their exact words, or "nothing; I noticed it myself">

**Suggested rule:** <one or two sentences, worded as the doc would say it>

**What happened:** <one or two sentences, with a link to the PR, comment or file>

**Doc it would change:** <path, or "not sure">

**Transcript:** <path>

**From:** <your Brief-ID, or "no brief">
```

- Your transcript, in Claude: `ls ~/.claude/projects/*/"$CLAUDE_CODE_SESSION_ID".jsonl`. In Codex: `find ~/.codex/sessions -name "*$CODEX_THREAD_ID.jsonl"`.
- Don't edit the doc that would hold the rule. The ombudsman writes every rule, since two lemons writing one rule is how contradictions start.
- Don't message the ombudsman. It reads the folder.

## 3. Go on

If your user said it, follow the rule yourself for the rest of your session. Name the file in one line of your final message, so they know their words were kept.
