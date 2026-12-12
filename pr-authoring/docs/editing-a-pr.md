---
package: author
load-when:
  - command: '\bgh pr edit\b[^\n|;&]*\s(--body|--body-file|-b|-F|--title|-t)\b'
    before: true
  - command: '\bgh api\b(?=[^\n|;&]*/pulls/\d+\b)(?=[^\n|;&]*\s(-X|--method)[ =]?PATCH\b)'
    before: true
  - command: '\bgh pr create\b'
    section: Nothing private in a public repo
    before: true
reminder: Fetch a PR's live body before you edit it. A public repo's PR says nothing about the user's own setup.
---

# Editing a PR

## Edit the live body

CI or the user may have changed a PR's description since you wrote it. Fetch the live body first, edit that copy, and update the PR from it:

```sh
gh api repos/OWNER/REPO/pulls/N --jq .body > live.md   # if this fails, stop: fetch again before editing
# edit live.md
test -s live.md && gh pr edit N --repo OWNER/REPO --body-file live.md
```

Edit the copy only after the fetch has succeeded. A failed fetch leaves the file empty or partial, and an edit on top of it would replace the description with your text alone, losing everyone else's changes. `test -s` still guards against sending an empty body, and `--repo` makes the update reach the PR you fetched, wherever you run it.

If `gh pr edit` fails with a Projects (classic) GraphQL warning, update the PR through the API instead, with the freshly fetched body: `test -s live.md && gh api -X PATCH repos/OWNER/REPO/pulls/N -F body=@live.md`.

## Nothing private in a public repo

`gh repo view OWNER/REPO --json visibility` says whether a repo is public. A PR to a public repo says nothing about the user's own setup:

- not the user's name, hosts or agents, or their lemons' names;
- not their configuration, or which software they run and how it is set up;
- not what their own documents are about.

That covers the title, description, commit messages and comments, and the code, tests and docs the PR adds. Write "a user" or "a host", and invent names for tests and examples. Report a live check by what it showed, not with its real arguments or the setup it ran on.

## Linking a line in the diff

To link a line in a PR's Files changed view, use `https://github.com/OWNER/REPO/pull/N/files#diff-<sha256>R<line>` for the new side, or `L<line>` for the old side. `<sha256>` is the SHA-256 hex digest of the file's path in the repo:

```sh
python3 -c "import hashlib; print(hashlib.sha256(b'path/to/file.py').hexdigest())"
```
