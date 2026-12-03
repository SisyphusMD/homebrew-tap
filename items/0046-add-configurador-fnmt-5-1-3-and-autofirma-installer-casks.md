# #46 Add Configurador FNMT 5.1.3 and AutoFirma installer casks

- Kind: issue, state: closed, by cody, created 2026-12-02T14:25:13-08:00
- Labels: type:feature; milestone: none

Anna Bryant's Macs need the Configurador FNMT and AutoFirma (bryantserver/macos#367). Add `configurador-fnmt` (publisher URL and pinned SHA-256; not mirrored because the package license restricts transfer to third parties) and `autofirma-installer` (stages the vendor installer only, since its package shows a Keychain dialog and the upstream cask bundles Keychain-removing uninstall steps). Parse casks in the Tests workflow and add tests for both.

## cody, 2026-12-02T15:24:38-08:00

Moved to a private tap; superseded.
