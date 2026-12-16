# draft-for-approval

A lemon drafts every piece of text it would send on your behalf (a PR comment, a chat message, an email) in a Markdown file, each with an approval checkbox. It sends only what you check, exactly as it reads when you check it, so you can rewrite a draft in place before approving it. A reply your rules say needs no draft, such as one confirming that a requested change was made, goes out directly.

The bundle is one skill, `draft-for-approval`.

## Turning it on

Clone this repo once, then add its skills to lemonaid's config:

```toml
[[skills.sources]]
name = "grove-practices-drafts"
path = "~/src/grove-practices/draft-for-approval/skills"
```

```sh
lemonaid skills install draft-for-approval
```

The skill is optional in its source, so it installs only when named.

## Making it yours

Add your conventions in `~/.lemons/skills/draft-for-approval/overlay.md`, which lemonaid appends to the skill: where draft files go, how a lemon marks text it wrote, who approves. Rerun `lemonaid skills install` after editing it.
