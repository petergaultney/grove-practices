# pr-authoring

How a lemon takes its own PR from opening to merge-ready without asking the user at each step: open it as a draft, mark it ready once its reviewer is done, edit its description safely, keep the user's private setup out of public repos, and let CI do the full test run.

The bundle is three docs, delivered by lemonaid's [doc delivery](https://github.com/petergaultney/lemonaid/blob/main/docs/doc-delivery.md):

| Doc | Package | What it covers |
|---|---|---|
| `opening-a-pr.md` | `author` | Push and open your PR yourself, as a draft, and mark it ready once its reviewer has no open findings. Report what you checked. Brought back on `git push`, `gh pr create` and `gh pr ready`. |
| `editing-a-pr.md` | `author` | Fetch the live body before editing it, keep the user's setup out of a public repo's PRs, and link a line in the diff. In each context window, the first `gh pr create` is refused until the lemon has read the public-repo section. The first `gh pr edit` of a title or body, or `gh api` PATCH of a PR, is refused until it has read the doc. Each refused command goes through when run again. |
| `testing.md` | `author` | After the first round of development, run only the tests for what you touched, and let CI run the rest. Brought back on common test commands. |

It fits with [grove-basics](../grove-basics/README.md), which says to watch every PR you open and start its reviewer, and [review-workflow](../review-workflow/README.md), which says how the review runs.

## Turning it on

Clone this repo once, and add the bundle's docs folder to `[docs] roots`:

```toml
[docs]
mode = "packages"
roots = ["~/notes/lemons", "~/src/grove-practices/pr-authoring/docs"]
```

The docs reach a lemon in `packages` mode. A `classic` lemon gets them only through a package that names its group or its lead; see lemonaid's [config docs](https://github.com/petergaultney/lemonaid/blob/main/docs/config.md#docs).

## Saying who is an author

The docs join a package named `author`, the same one review-workflow uses. Its README has a starting point for the package's index doc.

## Making it yours

Put your own rules beside these, in a doc of yours that joins the same package: which repos are public, who may merge, how your CI reports. Your doc reaches the same lemons, and this bundle keeps following upstream changes.
