# cflow-checks

Release files for `cflow-checks`, the checks a repo runs from its own root: `docs`, `docs-only`, `guard`, `ratchet`, `residue`, `stages` and `weight`. They are built from a private repo; this repo holds only its releases and this README, which each release refreshes. Each release carries `cflow-checks.mjs` (the checker, run with Node 22 or later), `cflow-checks` (the launcher), `release.json` and `SHA256SUMS`.

## Using it

1. Commit two files at the repo's root: `cflow-checks.json`, which pins a release's `version` and its `cflow-checks.mjs` `sha256` and holds the `checks` settings (`{}` for the defaults), and the launcher `cflow-checks` from that release, executable.
2. Run `./cflow-checks docs`, or `./cflow-checks stages "<command>" …` to run each command as one stage of `check`. The launcher downloads the pinned release once, trying a failed download up to three more times, checks its SHA-256 against the pin and runs it.
   `./cflow-checks guard` runs the lint guard: focused and skipped tests, and suppressions without a rule or a reason.
   `./cflow-checks ratchet` is a repo's `lint`: it runs the residue scan, the lint guard and the linter `lint-ratchet.json` names, and holds what they find to that file's counts, which only go down.
   `./cflow-checks weight [--kind KIND] (--base BASE --head HEAD | PATH ...)` weighs a code change by its reach and prints `weight: contained`, `linked` or `foundation`, then one `because:` line per reason. It reads the paths changed since `BASE`'s merge base with `HEAD`, reading the repo as `HEAD` has it, all but the pin's `checks.weight.sourceRoots`, which comes from the working tree's `cflow-checks.json`; or the paths given, against the working tree. A change is foundation when a path is a lockfile, a toolchain pin or a CI workflow, matches a `- Sensitive: \`<glob>\`` line in `SETTINGS.md`'s Stakes section (a path from the repo root, `*` and `?` within one folder, `**` across folders), or the workspace layout can't be read; linked when its paths span two areas or workspace members, a path is outside any source root or is a schema or test-setup file, or another area names a changed file by its module path or file name; else contained. An area is the first folder under a source root, `src/` in each member unless the pin's `checks.weight.sourceRoots` lists others; members come from bun, npm or pnpm workspaces, uv or cargo. `--kind feature` raises it to at least linked, `dependency` and `migration` to foundation, `fix` and `refactor` not at all. It exits 2, with no weight, when it can't run.
   In a pull request's CI, `./cflow-checks docs-only` answers `code=true` or `code=false` for whether the diff touches more than prose, also into `$GITHUB_OUTPUT`; its `code` and `prose` patterns are the pin's `checks.docs-only`, matched as a bash `case` does under `LC_ALL=C`, except that a bracket holding `[.` or `[=` is refused, since bash versions disagree on them.
3. Run `./cflow-checks upgrade` to move the pin and the launcher to the newest release on the same line, or, when the pin is already the newest, to refresh a launcher older than its release's.

## Versions

Versions are `0.<line>.<patch>`. The line moves when a release can newly fail a repo that passed, or a command or option goes; the patch moves for everything else, a fix or an addition that can't fail anything.
So `./cflow-checks upgrade` is always safe, and `./cflow-checks upgrade --major` crosses to a newer line only after you've read its release notes.
0.3.0 follows 2.2.0 and retires the 1.x and 2.x releases. A 1.x or 2.x release's own `upgrade` can't see 0.3.0 as newer, so a pin on one moves by hand: set its `version` and `sha256` to 0.3.0's (its `release.json`), and replace `cflow-checks` with 0.3.0's launcher.
