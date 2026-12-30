# #54 chore(ci): drop the workflow permissions field (Forgejo ignores it and warns on every run, #53)

- Kind: pull, state: closed, by cody, created 2026-12-29T21:26:14-08:00
- Labels: merge-queue; milestone: none
- chore/workflow-permissions -> main, merged: True

Closes #53.

Forgejo does not support `permissions` in workflows: it ignores the field and shows a warning on every run. This removes it from `tap-release.yml`, `tests.yml`. No job changes what it does or may do.

Workflows under `.github/` are left alone, because GitHub does use the field there.

No tests: only an ignored field is removed.


## forgejo-actions, 2026-12-29T21:26:22-08:00

<!-- ai-review -->
**AI review** of `c59e28d654`: Clean, minimal change removing the `permissions` field from two Forgejo workflow files where it was ignored and caused a warning. No behavior change, no security regression (the field was never enforced), and the `.github/` workflows are correctly left untouched.

No findings.

Disagree? Reply on this PR with your reasoning; the reviewer re-reads every reply.
<!-- ai-review-state W10= -->
