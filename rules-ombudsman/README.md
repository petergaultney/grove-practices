# rules-ombudsman

A long-lived lemon that keeps your rules for lemons consistent. When a lemon breaks a written rule, it reports to the ombudsman, which finds the doc that misled it and fixes the doc that owns the rule. Every rule lives in one place, so a change edits one file and copies can't drift apart.

The bundle is one doc and three skills:

| Part | How it's delivered | What it covers |
|---|---|---|
| `docs/ombudsman.md` | doc, `ombudsman` package | The ombudsman's job: verify the user's words, find the doc cause, fix the owner, reply once, log the report, and run lemonaid's rule check. |
| `skills/rule-violation` | skill | A lemon that broke a rule sends the ombudsman one message with the rule, what it did, what led it there, its transcript and its return address, then fixes its own work and goes on. |
| `skills/rule-suggestion` | skill | A lemon given a new rule, or that notices a gap, writes one file in the user's rule-suggestions folder with the user's words, the suggested rule and its transcript. The ombudsman reviews the folder in batches. |
| `skills/one-rule-one-place` | skill | Before changing a rule, find every file that states it, edit only its owner, and turn the copies into pointers. |

## Turning it on

Clone this repo once. Add the docs folder to your existing `[docs] roots`, keeping the roots you already have, and add the skills source to lemonaid's config. The paths here are examples:

```toml
[docs]
mode = "packages"
roots = [
  "~/notes/lemons",
  "~/src/grove-practices/grove-basics/docs",
  "~/src/grove-practices/rules-ombudsman/docs",
]

[[skills.sources]]
name = "grove-practices-ombudsman"
path = "~/src/grove-practices/rules-ombudsman/skills"
```

```sh
lemonaid skills install rule-violation rule-suggestion one-rule-one-place
```

The skills are optional in their source, so they install only when named.

Set up the ombudsman in this order, so it gets its package from its first turn:

1. Write its brief as `rules-ombudsman.md`, so lemons reach it with `lemonaid tell rules-ombudsman`. The brief's frontmatter holds its Brief-ID.
2. Say which lemon gets the `ombudsman` package in a doc of your own, in one of your `roots` folders, matching that whole Brief-ID. A partial match would also hand the role to, say, a reviewer whose Brief-ID mentions the ombudsman:

```yaml
# ~/notes/lemons/packages/ombudsman.md
---
package-for:
  - brief-text: '(?m)^brief-id: DeskName\.rules-ombudsman$'
---
```

3. Start the ombudsman with the brief attached: `lemonaid place open <key> --brief <file>`. lemonaid picks a lemon's packages when its session starts.

To have lemonaid's rule check report likely breaks to it, follow lemonaid's [rule-check setup](https://github.com/petergaultney/lemonaid/blob/main/docs/rules.md#turning-it-on): install its hooks, write a pattern file, set `[rules] report_to` to the ombudsman, and promote the file with `lemonaid rules check --promote`. The hook reads only the promoted copy.

## Making it yours

Add a table of which file owns each rule, and point the `one-rule-one-place` skill at it in an overlay (`~/.lemons/skills/one-rule-one-place/overlay.md`). Name your lemon docs' folders there too, so the search covers them.

Suggestions go in `~/.lemons/rule-suggestions/` unless an overlay of `rule-suggestion` (`~/.lemons/skills/rule-suggestion/overlay.md`) names another folder. Pick one every lemon can write and the ombudsman can read. If your always-loaded docs tell lemons to write your feedback into the docs themselves, point them at `rule-suggestion` instead, so the folder gets every new rule.
