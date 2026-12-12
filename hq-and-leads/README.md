# hq-and-leads

Who coordinates a group of lemons. One control center, or HQ, watches every lemon for the user, takes whatever the user mentions, and creates the leads. Each lead runs one area of work, usually one lemonaid group, and hands that work to children it creates and parents.

The bundle is two docs, delivered by lemonaid's [doc delivery](https://github.com/petergaultney/lemonaid/blob/main/docs/doc-delivery.md):

| Doc | Package | What it covers |
|---|---|---|
| `control-center.md` | `hq` | What the control center does: who it parents, how it keeps the user informed without polling, what it leaves to leads, and its cleanup sweep. |
| `leads.md` | none | What a lead is and how it coordinates its children, cleans up after them and restacks their PRs. Brought back when a lemon writes a child brief, tosses a place or reparents a child. |

It builds on [grove-basics](../grove-basics/README.md), which has the rules every lemon follows.

## Turning it on

Clone this repo once, and add the bundle's docs folder to `[docs] roots`, next to grove-basics' and any other roots you already have:

```toml
[docs]
mode = "packages"
roots = [
  "~/notes/lemons",
  "~/src/grove-practices/grove-basics/docs",
  "~/src/grove-practices/hq-and-leads/docs",
]
```

The docs reach a lemon in `packages` mode. A `classic` lemon gets them only through a package that names its group or its lead; see lemonaid's [config docs](https://github.com/petergaultney/lemonaid/blob/main/docs/config.md#docs).

## Saying which lemon is the control center

`control-center.md` joins a package named `hq`. Say which lemon gets it in a doc of your own, in one of your `roots` folders. If your control center's brief has `control-center` in its Brief-ID:

```yaml
# ~/notes/lemons/packages/hq.md
---
package-for:
  - brief-text: '(?m)^brief-id: .*control-center'
---
```

## Making it yours

Put your own rules beside these, in a doc of yours that joins the `hq` package: where its running list lives, how often its sweep runs, which groups you keep. Your doc reaches the same lemon, and this bundle keeps following upstream changes.
