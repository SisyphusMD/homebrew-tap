# SisyphusMD Homebrew tap

Formulae for SisyphusMD projects:

```sh
brew tap --custom-remote sisyphusmd/tap https://forgejo.bryantserver.com/SisyphusMD/homebrew-tap.git
brew trust sisyphusmd/tap    # one-time; Homebrew 6+ won't load a third-party tap until trusted
```

See [CONTRIBUTING.md](CONTRIBUTING.md) to propose a change.

## Merging

Pull requests merge through the merge queue: label a green PR `merge-queue` and the queue tests it on top of `main` and merges it.
