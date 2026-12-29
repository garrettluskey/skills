# Live-run rule

Applies only with `--gate --live-run`. It checks that the PR shows its final code running in the real app, not only in tests.

- **Needed** when the PR changes code the app runs in normal use, refactors included. Not for tests, docs, CI, tools, debug-only commands, comments, renames or translations.
- **Shown** when the PR gives the commit, the setup (such as the server and clients) and the result, with a readable screenshot, video or log of the change's main path. Debug commands may set up the scene.
- **Final code only:** commits after the run may only touch things that need no live run, or merge the base branch.
- **Not possible** needs a specific reason and an automated test that covers the change. "Pending" or "not run" isn't a reason.
- **Missing:** set `event` to `REQUEST_CHANGES` and add one bullet after the score table, `**Live run needed**: <what to run, what it should show, what to add to the PR>`, in at most three sentences. Don't lower scores for it or start the app yourself. If nothing else blocks the PR, say the code is ready in the opening summary.

The rule can only turn an `APPROVE` into a `REQUEST_CHANGES`, never the other way around. Items the gate dropped stay dropped.
