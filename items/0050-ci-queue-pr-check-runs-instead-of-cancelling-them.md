# #50 ci: queue PR check runs instead of cancelling them

- Kind: pull, state: closed, by cody, created 2026-12-07T13:48:41-08:00
- Labels: none; milestone: none
- refs/pull/50/head -> main, merged: True

Refs SisyphusMD/project-rules#183

Re-copy of the shared CI caller after SisyphusMD/project-rules#202: `cancel-in-progress: false` keeps PR check runs queued instead of cancelled, because Forgejo kept re-posting a cancelled run's "Has been cancelled" failure over the newer green run. Copies match requires it.

No tests: copies the shared CI caller; the shared gate's Copies match check proves the copy.


Re-run after SisyphusMD/project-rules#202 merged.

## forgejo-actions, 2026-12-07T13:57:17-08:00

<!-- ai-review -->
**AI review** of `c1a03c21df`: Single-line re-copy of the shared CI caller (cancel-in-progress: true → false) to fix the cancelled-run status-overwrite bug from project-rules#183/#202. The diff is minimal, the 'No tests' justification is valid for a shared-workflow re-copy verified by the Copies match gate, and the added comments correctly document the tradeoff (stuck runs must be cancelled by hand). No issues found.

No findings.

Disagree? Reply on this PR with your reasoning; the reviewer re-reads every reply.
<!-- ai-review-state W10= -->
