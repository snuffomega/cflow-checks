# cflow-checks

Release files for `cflow-checks`, the checks a repo runs from its own root: `docs`, `docs-only`, `guard`, `ratchet`, `replay`, `residue` and `stages`. They are built from a private repo; this repo holds only its releases and this README, which each release refreshes. Each release carries `cflow-checks.mjs` (the checker, run with Node 22 or later), `cflow-checks` (the launcher), `release.json` and `SHA256SUMS`.

## Using it

1. Commit two files at the repo's root: `cflow-checks.json`, which pins a release's `version` and its `cflow-checks.mjs` `sha256` and holds the `checks` settings (`{}` for the defaults), and the launcher `cflow-checks` from that release, executable.
2. Run `./cflow-checks docs`, or `./cflow-checks stages "<command>" …` to run each command as one stage of `check`. The launcher downloads the pinned release once, trying a failed download up to three more times, checks its SHA-256 against the pin and runs it.
   `./cflow-checks guard` runs the lint guard: focused and skipped tests, and suppressions without a rule or a reason.
   `./cflow-checks ratchet` is a repo's `lint`: it runs the residue scan, the lint guard and the linter `lint-ratchet.json` names, and holds what they find to that file's counts, which only go down.
   `./cflow-checks replay` names each test file that no `Red replay command` line in the repo's `SETTINGS.md` Testing section matches, by its glob: tracked files and untracked ones git doesn't ignore. It only warns, exit 0, until 3.0.0, which fails on such a file. A repo with no such line has no recipe yet, and passes.
   In a pull request's CI, `./cflow-checks docs-only` answers `code=true` or `code=false` for whether the diff touches more than prose, also into `$GITHUB_OUTPUT`; its `code` and `prose` patterns are the pin's `checks.docs-only`, matched as a bash `case` does under `LC_ALL=C`, except that a bracket holding `[.` or `[=` is refused, since bash versions disagree on them.
3. Run `./cflow-checks upgrade` to move the pin and the launcher to the newest release in the same major, or, when the pin is already the newest, to refresh a launcher older than its release's.

## Versions

A major is anything that can newly fail a repo that passed, or a command or option that goes; a minor adds what can't fail anything; a patch only fixes.
So `./cflow-checks upgrade` is always safe, and `./cflow-checks upgrade --major` crosses a major only after you've read its release notes.
