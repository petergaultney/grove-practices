# review-workflow

Every comment a lemon might post on a PR is first discussed in a local review doc, with the PR's context, a summary of each reviewer thread, the lemon's read of it, and the exact reply it proposes. You approve each reply by checking its box, and the lemon posts only what you approved. A few replies that say nothing new, such as confirming that a requested change was made, go out without a draft.

The bundle is four docs, delivered by lemonaid's [doc delivery](https://github.com/petergaultney/lemonaid/blob/main/docs/doc-delivery.md):

| Doc | Package | What it covers |
|---|---|---|
| `review-docs.md` | `author`, `reviewer` | Where a PR's review doc lives, its sections, and who owns it. |
| `posting-to-github.md` | `author`, `reviewer` | Post only approved drafts, in their existing thread, and which replies need no draft. Brought back before any `gh pr comment`, `gh pr review`, `gh api` post to a PR or GraphQL comment or review mutation, and that first call is refused until the lemon has read it. |
| `reviewing.md` | `reviewer` | Review the problem, approach, correctness and risk before line-level findings, and which Status and task handling follow from who wrote the PR. |
| `starting-a-reviewer.md` | `author` | The reviewer of your own PR starts beside you, in a new window of your place, never in a place of its own. Brought back before a `lemonaid place open` with a `review/` key. The first such call in each context window is refused until the lemon has read it, for every lemon in `packages` mode. |

It relies on the [draft-for-approval](../draft-for-approval/README.md) bundle for the draft format, so turn that on too.

## Turning it on

Clone this repo once, and add the bundle's docs folder to `[docs] roots`:

```toml
[docs]
mode = "packages"
roots = ["~/notes/lemons", "~/src/grove-practices/review-workflow/docs"]
```

The docs reach a lemon in `packages` mode. A `classic` lemon gets them only through a package that names its group or its lead; see lemonaid's [config docs](https://github.com/petergaultney/lemonaid/blob/main/docs/config.md#docs).

## Saying who is an author and who is a reviewer

The docs join packages named `author` and `reviewer`, but don't say which lemons those are. Each user says so in a doc of their own, in one of their `roots` folders. A starting point, matching the brief lemonaid's review template writes:

```yaml
# ~/notes/lemons/packages/reviewer.md
---
package-for:
  - brief-text: 'A cross-harness review of'
---
```

```yaml
# ~/notes/lemons/packages/author.md
---
package-for:
  - brief: true
    branch: not-default
    not:
      brief-text: 'A cross-harness review of'
---
```

`branch: not-default` needs `[docs] default-branch-check`. Without it, drop that line.

## Making it yours

Put your own rules beside these, in a doc of yours that joins the same package: where your review docs live, how a lemon signs its comments, which repos are public. Your doc reaches the same lemons, and this bundle keeps following upstream changes.
