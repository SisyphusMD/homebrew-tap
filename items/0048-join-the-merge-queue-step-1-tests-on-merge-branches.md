# #48 Join the merge queue (step 1: tests on merge branches)

- Kind: issue, state: closed, by cody, created 2026-12-07T10:56:21-08:00
- Labels: type:chore; milestone: none

This repo is joining the merge queue (step 1 of the project-rules adoption order).

Plan:
- The Tests workflow also runs on pushes to `gitea-mq/**`, with the required job running there rather than skipping, and a concurrency group per ref.
- Decide how the `Tap release / Formula provenance (pull_request_target)` check is covered, since the queue drops `pull_request_target` contexts on the merge branch.
- Check whether anything merges PRs here automatically (Renovate or the generated release PRs) and switch it to labelling if so.

Proof: the same commit merged onto main, pushed to a `gitea-mq/proof-N` branch, with the required job passing under the push event.
