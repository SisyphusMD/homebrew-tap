# #49 ci: join the merge queue (Tests on merge branches)

- Kind: pull, state: closed, by cody, created 2026-12-07T11:31:49-08:00
- Labels: none; milestone: none
- refs/pull/49/head -> main, merged: True

Closes #48

Step 1 of joining the merge queue.

- Tests also runs on pushes to `gitea-mq/**`. The job condition is true for non-PR events, so `Formula syntax` runs there and never skips. Concurrency is per ref; only pull request runs cancel superseded runs.
- Provenance: `Tap release / Formula provenance (pull_request_target)` is dropped by the queue on the merge branch, so it stays enforced on the PR itself. It verifies a generated PR's head against PyPI and the source release, and its script needs the PR's head ref, base and head SHAs, which a push event does not carry. The merge branch differs from the verified head only where main moved, and an overlapping change to a formula conflicts and fails the queue. Accepted as is; CONTRIBUTING says so.
- Nothing here merges automatically: no Renovate config, and the generated PRs are opened by the source repos' workflows and merged by hand. No labelling change is needed.

Proof: the same commit pushed to `gitea-mq/proof-48` ran `Tests / Formula syntax (push)` and passed; the branch is deleted. No release or publish workflow triggers on push.


## forgejo-actions, 2026-12-07T11:35:22-08:00

<!-- ai-review -->
**AI review** of `2a14a531fb`: Clean, minimal step-1 change to run the Tests workflow on gitea-mq/** push events with per-ref concurrency, plus matching CONTRIBUTING.md documentation. The provenance-check gap is explained and accepted per the issue's plan, and the proof method matches what issue #48 prescribes.

No findings.

Disagree? Reply on this PR with your reasoning; the reviewer re-reads every reply.
<!-- ai-review-state W10= -->
