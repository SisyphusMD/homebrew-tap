# #52 docs: say pull requests merge through the merge queue

- Kind: pull, state: closed, by cody, created 2026-12-07T14:35:29-08:00
- Labels: merge-queue; milestone: none
- refs/pull/52/head -> main, merged: True

Closes #51

One line in `README.md`. Branched one commit behind `main` on purpose: this PR is the proof that the queue tests a behind PR on `gitea-mq/<n>` and merges it.

No tests: documentation only.

## forgejo-actions, 2026-12-07T14:41:09-08:00

<!-- ai-review -->
**AI review** of `ccd94a3c78`: The ci.yml hunk in the diff is a merge-base artifact, not a change this PR introduces: the branch was cut from a commit that already contains the re-copy PR's ci.yml, while the merge base predates it. The author's explanation (specific blob hash, Copies match dependency) is technically sound. The actual change is the new README.md documenting the merge queue, which correctly serves issue #51.

### Withdrawn

- **F1** (blocking, `.forgejo/workflows/ci.yml:18`) Unrelated workflow change in a docs PR (rule 7): The ci.yml hunk is a diff artifact from the merge base predating the re-copy PR, not a change this PR introduces. The branch's ci.yml is byte-identical to main's (blob 634b313); the hunk appears only because the merge base is older. Rule 7 is satisfied.
  - Reviewer: Withdrawn. Your explanation is technically correct: when the branch is based on a commit that already includes the re-copy PR but the merge base predates it, the diff shows the inherited change even though the PR doesn't introduce it. The net effect against main is the README.md addition only.
- **F2** (blocking, `.forgejo/workflows/ci.yml:18`) 'No tests: documentation only' does not hold: Since the ci.yml hunk is a diff artifact and not a change this PR makes, the PR is genuinely documentation-only. The 'No tests: documentation only' justification is accurate.
  - Reviewer: Withdrawn. With the ci.yml hunk confirmed as a merge-base artifact, the PR is docs-only and the justification holds.


Disagree? Reply on this PR with your reasoning; the reviewer re-reads every reply.
<!-- ai-review-state W3siaWQiOiAiRjEiLCAiZmlsZSI6ICIuZm9yZ2Vqby93b3JrZmxvd3MvY2kueW1sIiwgImxpbmUiOiAxOCwgInNldmVyaXR5IjogImJsb2NraW5nIiwgInN0YXR1cyI6ICJ3aXRoZHJhd24iLCAidGl0bGUiOiAiVW5yZWxhdGVkIHdvcmtmbG93IGNoYW5nZSBpbiBhIGRvY3MgUFIgKHJ1bGUgNykiLCAiZGV0YWlsIjogIlRoZSBjaS55bWwgaHVuayBpcyBhIGRpZmYgYXJ0aWZhY3QgZnJvbSB0aGUgbWVyZ2UgYmFzZSBwcmVkYXRpbmcgdGhlIHJlLWNvcHkgUFIsIG5vdCBhIGNoYW5nZSB0aGlzIFBSIGludHJvZHVjZXMuIFRoZSBicmFuY2gncyBjaS55bWwgaXMgYnl0ZS1pZGVudGljYWwgdG8gbWFpbidzIChibG9iIDYzNGIzMTMpOyB0aGUgaHVuayBhcHBlYXJzIG9ubHkgYmVjYXVzZSB0aGUgbWVyZ2UgYmFzZSBpcyBvbGRlci4gUnVsZSA3IGlzIHNhdGlzZmllZC4iLCAicmVzcG9uc2UiOiAiV2l0aGRyYXduLiBZb3VyIGV4cGxhbmF0aW9uIGlzIHRlY2huaWNhbGx5IGNvcnJlY3Q6IHdoZW4gdGhlIGJyYW5jaCBpcyBiYXNlZCBvbiBhIGNvbW1pdCB0aGF0IGFscmVhZHkgaW5jbHVkZXMgdGhlIHJlLWNvcHkgUFIgYnV0IHRoZSBtZXJnZSBiYXNlIHByZWRhdGVzIGl0LCB0aGUgZGlmZiBzaG93cyB0aGUgaW5oZXJpdGVkIGNoYW5nZSBldmVuIHRob3VnaCB0aGUgUFIgZG9lc24ndCBpbnRyb2R1Y2UgaXQuIFRoZSBuZXQgZWZmZWN0IGFnYWluc3QgbWFpbiBpcyB0aGUgUkVBRE1FLm1kIGFkZGl0aW9uIG9ubHkuIn0sIHsiaWQiOiAiRjIiLCAiZmlsZSI6ICIuZm9yZ2Vqby93b3JrZmxvd3MvY2kueW1sIiwgImxpbmUiOiAxOCwgInNldmVyaXR5IjogImJsb2NraW5nIiwgInN0YXR1cyI6ICJ3aXRoZHJhd24iLCAidGl0bGUiOiAiJ05vIHRlc3RzOiBkb2N1bWVudGF0aW9uIG9ubHknIGRvZXMgbm90IGhvbGQiLCAiZGV0YWlsIjogIlNpbmNlIHRoZSBjaS55bWwgaHVuayBpcyBhIGRpZmYgYXJ0aWZhY3QgYW5kIG5vdCBhIGNoYW5nZSB0aGlzIFBSIG1ha2VzLCB0aGUgUFIgaXMgZ2VudWluZWx5IGRvY3VtZW50YXRpb24tb25seS4gVGhlICdObyB0ZXN0czogZG9jdW1lbnRhdGlvbiBvbmx5JyBqdXN0aWZpY2F0aW9uIGlzIGFjY3VyYXRlLiIsICJyZXNwb25zZSI6ICJXaXRoZHJhd24uIFdpdGggdGhlIGNpLnltbCBodW5rIGNvbmZpcm1lZCBhcyBhIG1lcmdlLWJhc2UgYXJ0aWZhY3QsIHRoZSBQUiBpcyBkb2NzLW9ubHkgYW5kIHRoZSBqdXN0aWZpY2F0aW9uIGhvbGRzLiJ9XQ== -->

## cody, 2026-12-07T15:04:10-08:00

The `ci.yml` hunk is not a change this PR makes. It is byte-identical to `main`'s `.forgejo/workflows/ci.yml` (blob 634b313, merged in the earlier re-copy PR) and appears only because this branch was cut one commit behind `main` on purpose: the PR is the merge-queue proof that a behind PR is tested on `gitea-mq/<n>` and merged. Against `main` (c177529b94) the net diff is the one documentation line, so rule 7 holds and "No tests: documentation only" is accurate. Without the copied file, the PR head would fail Copies match.
