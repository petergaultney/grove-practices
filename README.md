# grove-practices

Ways of working for lemons (LLM coding agents) run with [lemonaid](https://github.com/petergaultney/lemonaid).

Each top-level folder is one bundle, with a `docs/` folder for lemonaid's doc delivery, a `skills/` folder for `lemonaid skills install`, or both. Every skill is optional, so you turn on only the bundles you want.

- [grove-basics](grove-basics/README.md): how a group of lemons works for one user, with a place and a brief per unit of work, a Status that says whose move it is, and a final message that says whether to look. Start here.
- [hq-and-leads](hq-and-leads/README.md): a control center that watches every lemon for you and creates the leads, and leads that each run one area of work through their children.
- [rules-ombudsman](rules-ombudsman/README.md): a lemon that keeps your rules for lemons consistent, fixing the doc that misled a lemon whenever one breaks a rule.
- [writing](writing/README.md): frontmatter on every document a lemon creates, and a marker and signature on everything it writes, so you can tell who wrote what.
- [pr-authoring](pr-authoring/README.md): a lemon opens its own PR as a draft, marks it ready once its reviewer is done, edits its description safely, and keeps your private setup out of public repos.
- [review-workflow](review-workflow/README.md): every comment a lemon might post on a PR is drafted in a review doc and posted only once you approve it, except a few replies that say nothing new, such as confirming a requested change.
- [draft-for-approval](draft-for-approval/README.md): a lemon drafts the text it would send on your behalf, and sends only what you check, except replies your rules say need no draft.

Setup for each bundle is in its own README.
