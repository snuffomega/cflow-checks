# cflow-checks

Release files for `cflow-checks`, a docs checker a repo runs from its own root. They are built from a private repo; this repo holds only its releases. Each release carries `cflow-checks.mjs` (the checker, run with Node 22 or later), `cflow-checks` (the launcher), `release.json` and `SHA256SUMS`.

## Using it

1. Commit two files at the repo's root: `cflow-checks.json`, which pins a release's `version` and its `cflow-checks.mjs` `sha256` and holds the `checks` settings (`{}` for the defaults), and the launcher `cflow-checks` from that release, executable.
2. Run `./cflow-checks docs`. The launcher downloads the pinned release once, checks its SHA-256 against the pin and runs it.
3. Run `./cflow-checks upgrade` to move the pin and the launcher to the newest release in the same major, or, when the pin is already the newest, to refresh a launcher older than its release's.

## Versions

A major is anything that can newly fail a repo that passed, or a command or option that goes; a minor adds what can't fail anything; a patch only fixes.
So `./cflow-checks upgrade` is always safe, and `./cflow-checks upgrade --major` crosses a major only after you've read its release notes.
