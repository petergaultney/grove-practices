---
package: author
load-when:
  - command: '^(?:\S*/)?lemonaid\s+place\s+open\s+[''"]?review/'
    before: true
reminder: The reviewer of your own PR starts beside you with `lemonaid lemon start` and no window target, never in a place of its own.
---

# Where your PR's reviewer runs

The reviewer of a PR you wrote runs beside you, in a new window of your own place, so the user finds the work and its review together. Write its brief as the `brief` skill's "Start a reviewer" says. Then start it with `lemonaid lemon start` and no window target, which opens a new window beside you; the skill's example names a window (`:<review-window>`), so leave that out. For example, with the brief path that `brief new` printed:

```sh
lemonaid lemon start --preset codex --brief ~/.lemons/brief/2026-12-11-review-repo-12-topic.md --parent parent --name "Review repo#12 topic" --prompt "Review repo#12 topic. Instructions are in ~/.lemons/brief/2026-12-11-review-repo-12-topic.md; follow them."
```

`--parent self` makes the reviewer your child, so its cleanup is yours. `--parent parent` makes it your sibling, a child of your own parent. Use whichever your own rules say.

Never open a place for your own PR's reviewer with `lemonaid place open`.

Only a lemon reviewing someone else's PR, such as a lead reviewing a teammate's, opens a place for the review, because there is no author's place for the reviewer to share.

## Who the check reaches

The trigger refuses the first `lemonaid place open review/...` in each context window, with the key right after `open`, and shows this doc. A place named without `review/`, or a key after other options, isn't caught. It reaches every lemon in lemonaid's `packages` mode, not only authors, because lemonaid filters a trigger by the trigger's own keys, not by the doc's package. A lead opening a review place for someone else's PR has that first call refused, reads this doc, and runs the same command again, which goes through.
