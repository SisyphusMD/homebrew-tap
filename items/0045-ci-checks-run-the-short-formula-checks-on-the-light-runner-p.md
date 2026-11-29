# #45 ci(checks): run the short formula checks on the light runner pool (only light jobs belong there, #44)

- Kind: pull, state: closed, by cody, created 2026-11-28T19:19:39-08:00
- Labels: none; milestone: none
- refs/pull/45/head -> main, merged: True

Closes #44

Part of bryantserver/k8s#2956: only short, light jobs go to the light runner pool (Cody: "only light jobs should go to light runners").

Moved to `runs-on: ${{ vars.LIGHT_RUNNER || 'ubuntu-latest' }}`, no Docker, services or container:
- tests.yml Formula syntax (14 s average, 33 s max; apt installs Ruby, a small package)
- tap-release.yml Formula provenance (2 s average, 7 s max)


## forgejo-actions, 2026-11-28T19:26:23-08:00

<!-- ai-review -->
**AI review** of `1f3a03f044`: Clean two-line change moving the Formula syntax and Formula provenance jobs to the light runner pool with a safe fallback, exactly as specified in issue #44. No correctness, security, or rule violations found.

No findings.

Disagree? Reply on this PR with your reasoning; the reviewer re-reads every reply.
<!-- ai-review-state W10= -->

## cody, 2026-11-28T20:02:27-08:00

Status 2026-11-28 ~20:10 PT (session closed by Cody's request): CI was broken repo-wide by project-rules #171 until #175 merged (main now a65370f3). Left: update this branch onto its base so CI reruns against fixed main, confirm the moved jobs ran on a light runner and every required check is green, then merge via /forgejo-merge and prune the branch/worktree. Order per bryantserver/k8s#2956: project-rules #173 first, then archiver, homebrew-tap, whiskerless, dreame-valetudo, cody/agents (dispatch Cross-repo tests once after merge and confirm it ran on light), k8s last (message the Casa merge-order session first).

## cody, 2026-11-28T20:22:14-08:00

Status: every check is green except AI review, which errors on the SisyphusMD owner exemption (project-rules#178 is unreadable here: the org has no ISSUE_READ_TOKEN secret; another session owns that fix). Left: once that is fixed, re-trigger AI review (close and reopen), confirm the moved jobs ran on a light runner, merge via /forgejo-merge, prune the branch and worktree.


## cody, 2026-11-28T20:24:48-08:00

The owner exemption is reverted; re-running the AI review on this head.


## cody, 2026-11-28T20:28:53-08:00

Merged (main 4c913e4). Formula syntax ran on light-small-1-1; Formula provenance runs main copy under pull_request_target so it moves with this merge.
