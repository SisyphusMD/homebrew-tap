# #47 feat(casks): add Configurador FNMT and AutoFirma installer casks

- Kind: pull, state: closed, by cody, created 2026-12-02T14:31:09-08:00
- Labels: none; milestone: none
- refs/pull/47/head -> main, merged: False

Adds two casks for Anna's Macs (bryantserver/macos#367):

- `configurador-fnmt` 5.1.3: FNMT's own URL with a pinned SHA-256. Not mirrored: the package license (CESION clause) restricts transfer to third parties.
- `autofirma-installer` 1.9.2: stages the vendor zip only (`installer manual:`), because the package opens a Keychain dialog and the upstream cask's uninstall removes Keychain certificates.

The Tests workflow now also parses `Casks/*.rb`; new tests pin the cask shape.

Checked directly: all three downloads return 200 with the pinned digests, the AutoFirma zips contain the named pkg at top level, and the FNMT package receipt id really is spelled `certrerquest` (commented in the cask).

No tests: the casks themselves are not installable in CI (no macOS runner); structure is covered by tests/test_signing_casks.py.

Closes #46


## forgejo-actions, 2026-12-02T14:31:54-08:00

<!-- ai-review -->
**AI review** of `86cd9fb7ee`: Clean PR adding two signing casks with pinned digests, structural tests, and a workflow update to parse Casks/. No blocking issues found.

### Open

- **F1** (suggestion, `Casks/autofirma-installer.rb:10`) Missing `verified:` directive on AutoFirma URL: The FNMT cask pins its download domain with `verified: "descargas.cert.fnmt.es"`, but the AutoFirma cask omits `verified:`. Homebrew's default check (URL domain ⊆ homepage domain) passes here because both are `firmaelectronica.gob.es`, so this is not a correctness bug, but adding `verified: "firmaelectronica.gob.es"` makes the intent explicit and matches the pattern used in the sibling cask.


Disagree? Reply on this PR with your reasoning; the reviewer re-reads every reply.
<!-- ai-review-state W3siaWQiOiAiRjEiLCAiZmlsZSI6ICJDYXNrcy9hdXRvZmlybWEtaW5zdGFsbGVyLnJiIiwgImxpbmUiOiAxMCwgInNldmVyaXR5IjogInN1Z2dlc3Rpb24iLCAic3RhdHVzIjogIm9wZW4iLCAidGl0bGUiOiAiTWlzc2luZyBgdmVyaWZpZWQ6YCBkaXJlY3RpdmUgb24gQXV0b0Zpcm1hIFVSTCIsICJkZXRhaWwiOiAiVGhlIEZOTVQgY2FzayBwaW5zIGl0cyBkb3dubG9hZCBkb21haW4gd2l0aCBgdmVyaWZpZWQ6IFwiZGVzY2FyZ2FzLmNlcnQuZm5tdC5lc1wiYCwgYnV0IHRoZSBBdXRvRmlybWEgY2FzayBvbWl0cyBgdmVyaWZpZWQ6YC4gSG9tZWJyZXcncyBkZWZhdWx0IGNoZWNrIChVUkwgZG9tYWluIFx1MjI4NiBob21lcGFnZSBkb21haW4pIHBhc3NlcyBoZXJlIGJlY2F1c2UgYm90aCBhcmUgYGZpcm1hZWxlY3Ryb25pY2EuZ29iLmVzYCwgc28gdGhpcyBpcyBub3QgYSBjb3JyZWN0bmVzcyBidWcsIGJ1dCBhZGRpbmcgYHZlcmlmaWVkOiBcImZpcm1hZWxlY3Ryb25pY2EuZ29iLmVzXCJgIG1ha2VzIHRoZSBpbnRlbnQgZXhwbGljaXQgYW5kIG1hdGNoZXMgdGhlIHBhdHRlcm4gdXNlZCBpbiB0aGUgc2libGluZyBjYXNrLiIsICJyZXNwb25zZSI6ICIifV0= -->

## cody, 2026-12-02T15:24:38-08:00

Moved to a private tap; superseded.
