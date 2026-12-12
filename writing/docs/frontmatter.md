---
package: core
load-when:
  - create: '**/*.md'
reminder: Every Markdown document you create starts with YAML frontmatter naming its type, when and by whom it was created, who is responsible for it, and who has changed it.
---

# Frontmatter on documents lemons write

Every Markdown document a lemon creates starts with YAML frontmatter, so a reader can tell later who wrote it, when, and who answers for it. That holds wherever the document lives: notes, review docs, design docs, scratch. lemonaid writes a brief's frontmatter itself, so never write a brief's by hand.

Three exceptions:

- A file committed to a repo follows that repo's own conventions.
- Text you send somewhere else, such as a PR body or a comment draft, gets none.
- A file that only imports other docs, such as a harness's instruction file made of `@` lines, gets none.

## The keys

- `type`: required. A brief is always `Brief`. Use `Review` for a PR's review doc, `Design` for a design or exploration note, and `Notes` for anything else. Pick the closest.
- `created: { at: <ISO 8601 time with its UTC offset>, by: <your name> }`: required, written once and never changed. Take `at` from `date -Iseconds`. `by` is the name half of your Brief-ID, the half that starts with a capital letter, or your harness's name if you have no brief.
- `responsible-parties`: required, a list that starts with the user. Others may be added, but the user is never removed.
- `contributors`: required, a list of everyone who has changed the document, starting with its creator. A lemon that edits a document it didn't create adds its own name once.
- `status`: optional: `draft`, `stable` or `deprecated`.

```yaml
---
type: Notes
created: { at: 2026-10-22T08:05:00-04:00, by: TidalFox }
responsible-parties:
  - Ada Lovelace
contributors:
  - TidalFox
---
```

If a file already has frontmatter, add the keys to it, and never start a second block.
