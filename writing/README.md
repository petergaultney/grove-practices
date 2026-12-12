# writing

How lemons label what they write: frontmatter on every document they create, and a marker and signature on every comment, reply and PR description, so the user can always tell who wrote what.

The bundle is two docs, delivered by lemonaid's [doc delivery](https://github.com/petergaultney/lemonaid/blob/main/docs/doc-delivery.md):

| Doc | Package | What it covers |
|---|---|---|
| `frontmatter.md` | `core` | The YAML frontmatter every document a lemon creates starts with. Brought back when a lemon creates a Markdown file. |
| `signing.md` | `grove` | The `🍋` marker, a lemon's signature, and how to comment and reply inside a document. A lemon with a brief has it from its first turn, and it comes back after a compaction on `gh pr create`, `edit`, `comment` or `review`. |

The [review-workflow](../review-workflow/README.md) bundle leaves the marker and signature to you. This bundle is one way to fill that in.

## Turning it on

Clone this repo once, and add the bundle's docs folder to `[docs] roots`:

```toml
[docs]
mode = "packages"
roots = ["~/notes/lemons", "~/src/grove-practices/writing/docs"]
```

The docs reach a lemon in `packages` mode. A `classic` lemon gets them only through a package that names its group or its lead; see lemonaid's [config docs](https://github.com/petergaultney/lemonaid/blob/main/docs/config.md#docs).

## Saying who gets the packages

The docs join packages named `core` and `grove`. Say which lemons get each in docs of your own, in one of your `roots` folders. Every lemon gets `core`, and every lemon with a brief gets `grove`:

```yaml
# ~/notes/lemons/packages/core.md
---
package-for:
  - {}
---
```

```yaml
# ~/notes/lemons/packages/grove.md
---
package-for:
  - brief: true
---
```

[grove-basics](../grove-basics/README.md) uses the same `grove` package.

## Making it yours

Put your own rules beside these, in a doc of yours that joins the same package: your name as `responsible-parties`, a different marker, or where comments go. Your doc reaches the same lemons, and this bundle keeps following upstream changes.
