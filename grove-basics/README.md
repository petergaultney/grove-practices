# grove-basics

How a group of lemons works for one user without the user tracking each of them. Each unit of work gets its own place and a brief, a lemon's Status says whose move it is, lemons message each other instead of the user, and every turn ends with a final message that says whether the user needs to look.

The bundle is two docs, delivered by lemonaid's [doc delivery](https://github.com/petergaultney/lemonaid/blob/main/docs/doc-delivery.md):

| Doc | Package | What it covers |
|---|---|---|
| `the-grove.md` | `grove` | The rules: places, briefs, session names, docs as conversations, messaging, final messages, Statuses, watching PRs and starting reviewers. |
| `asking-the-user.md` | `grove` | A choice or text to approve is a section in a decisions doc, however short, and any other question the user can answer in a line is a thread in the brief. The brief's Needs points to each. Brought back on `lemonaid brief ask`, `lemonaid brief bullet` and `lemonaid brief status`, which a lemon runs to ask, add a Needs bullet or set its Status. |

How the control center and leads work is in the [hq-and-leads](../hq-and-leads/README.md) bundle. lemonaid's own `brief` skill has the commands. These docs are the practice on top of them. The [review-workflow](../review-workflow/README.md) and [draft-for-approval](../draft-for-approval/README.md) bundles fit with this one, and its rules point to them.

## Turning it on

Clone this repo once, and add the bundle's docs folder to `[docs] roots`:

```toml
[docs]
mode = "packages"
roots = ["~/notes/lemons", "~/src/grove-practices/grove-basics/docs"]
```

The docs reach a lemon in `packages` mode. A `classic` lemon gets them only through a package that names its group or its lead; see lemonaid's [config docs](https://github.com/petergaultney/lemonaid/blob/main/docs/config.md#docs).

## Saying who gets the grove package

The docs join a package named `grove`, but don't say which lemons get it. Say so in a doc of your own, in one of your `roots` folders. Every lemon with a brief is a good start:

```yaml
# ~/notes/lemons/packages/grove.md
---
package-for:
  - brief: true
---
```

## Making it yours

Put your own rules beside these, in a doc of yours that joins the same package: where lasting output goes, which models your lemons use, who your control center is. Your doc reaches the same lemons, and this bundle keeps following upstream changes.
