---
package: author
load-when:
  - command: '\b(pytest|py\.test|cargo test|go test|npm test)\b'
reminder: After a PR's first round of development, run only the tests for what you touched, push, and let CI run the rest.
---

# Tests and CI

Once a PR's first round of development is done, don't run the full test suite locally again. For a conflict resolution, a rebase, a review fix or another small change, run at most the tests for the files you touched, push, and let CI check the rest. Running the whole suite again costs time and tells you nothing CI won't.
