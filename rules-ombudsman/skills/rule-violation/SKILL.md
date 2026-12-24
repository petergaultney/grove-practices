---
name: rule-violation
description: Use when your user invokes it, or tells you that you broke one of their written rules for lemons. Send the rules ombudsman one message with the rule, what you did, what led you to it, your transcript and your return address; then fix what you can in your own work and go on.
---

# Rule violation

The rules ombudsman is a lemon that owns the docs' share of a broken rule. It finds why the docs let you break it, fixes the doc that owns the rule, and replies to you. The cause might be a contradiction, a misleading example, a rule you read too late or never, or a stale copy loaded when your session started. Your part is to report clearly, fix your own work, and keep going.

This is for a rule that is already written down. If your user is giving you a new rule, use the `rule-suggestion` skill if you have it, or otherwise follow their instructions for recording one.

## 1. Find the rule

Quote the rule exactly, with its file and line or heading. Search your user's lemon docs for it:

```bash
rg -n -i "<a few words from the rule>" <your user's lemon docs>
```

If no written rule says it, say so. That is a finding too.

## 2. Find what led you there

Name the doc, example, skill line or instruction you followed instead, and quote it with its file. This is the part the ombudsman most needs. Say "nothing I can point to" if that is the truth.

Also say whether the rule was in front of you: always loaded, read during this session (say when), or never read. Say what you know, since the ombudsman checks your transcript.

## 3. Send one message

Send one message, even when your user names several rules, with one section per rule:

```bash
lemonaid tell rules-ombudsman "$(cat <<'EOF'
## <the rule in a few words>

**Rule:** `<file>`, <line or heading>
> <the rule, quoted exactly>

**What my user said:**
> <their exact words, if they told you>

**What I did:** <the action, with a link to the PR, comment, file or command>

**What led me there:** <the doc, example or instruction, quoted with its file>

**Was the rule in front of me:** <always loaded / read at <time> / never read>

**Transcript:** <path>

**Return address:** <your Brief-ID>

**What I'm fixing now:** <what you will correct, or "nothing">
EOF
)"
```

- Your transcript, in Claude: `ls ~/.claude/projects/*/"$CLAUDE_CODE_SESSION_ID".jsonl`. In Codex: `find ~/.codex/sessions -name "*$CODEX_THREAD_ID.jsonl"`.
- Your return address: `lemonaid brief id --self`. With no brief, write "no brief", and `tell` puts your session in the message's header.
- If `tell` exits 1, the ombudsman isn't running: don't resend, and tell your parent.

## 4. Fix your own work, then go on

Correct what you did, where you can: change the Status, start the reviewer, revert the commit, or edit the comment. Don't delete something others have already replied to unless your user asks. Then go on with your task, without waiting for the ombudsman's reply.

Don't edit the doc that states the rule, or the doc that led you astray. The ombudsman owns those fixes, and two lemons editing the same rule at once is how contradictions start.

When the reply comes, do what it says, and answer it only if it asks you something.

## 5. Tell your user

End your turn with one or two lines: which rule, that you reported it, and what you fixed.
