# AS-459: Parallel laravel builds share one PHPStan cache, so the analyse gate can fail with no code error
Ticket: AS-459 @ 2026-12-23T23:46:03.542+0000

Approach: set PHPStan's `tmpDir` to a folder in the checkout and ignore that folder. Two config files, three added lines, nothing else.

## Global Constraints

- All gates green before the PR: `bash scripts/run-gates.sh --repo laravel AS-459-parallel-laravel-builds-share-one-phpsta`, run from the orchestrator root.
- No weakened invariant: PHPStan's level, `paths` and `treatPhpDocTypesAsCertain` stay as they are; no ignores, no baseline.
- No auto-merge by the implementer.
- Not touched: `src/`, `tests/`, `composer.json`, `.github/**`, `pint.json`, `.gitattributes`, README, CHANGELOG (nothing changes for package users), and every other repo.
- Never delete or edit `$TMPDIR/phpstan` on the machine: other repos' builds are using it.
- Project skills: none

## Chunk 1: Ignore the cache folder

**Files**

- Modify: .gitignore

Why: without the entry, the new cache folder would show as untracked after every analyse run.

**Interfaces**: consumes nothing. Hands chunk 2 an ignored `/.phpstan-cache` path, so no commit ever leaves the tree dirty.

**Behaviour**: add `/.phpstan-cache` directly after the `/.phpunit.result.cache` line, beside the other tool caches. Use exactly that spelling, with no trailing slash, as the ticket states it.

**Test scenarios** (commands, no PHPUnit test: this is tool config with no package behaviour)

- Ignored path: `git check-ignore -v .phpstan-cache` in the worktree names the new `.gitignore` line.

**ACs met**: AC2 (the ignore entry; the clean status after a real run is confirmed in chunk 2).

## Chunk 2: Keep the PHPStan cache in the checkout

**Files**

- Modify: phpstan.neon

Why: it sets no `tmpDir`, so PHPStan falls back to `$TMPDIR/phpstan`, shared by every checkout on the machine.

**Interfaces**: consumes chunk 1's ignore entry. Hands on nothing.

**Behaviour**: under `parameters`, after `treatPhpDocTypesAsCertain`, add a one-line comment and the setting, indented four spaces like its neighbours:

    # A cache per checkout, so parallel builds never share one.
    tmpDir: .phpstan-cache

PHPStan resolves the relative path against the folder holding `phpstan.neon`. `composer analyse`, `composer check` and CI all read this file, so no command changes.

**Test scenarios** (commands, run in the build worktree with dependencies installed)

- First run writes locally: `composer analyse` reports `[OK] No errors`, as on `main`, and `.phpstan-cache/resultCache.php` exists.
- Second run restores: `vendor/bin/phpstan analyse --memory-limit=512M -vv` prints `Result cache restored` and reports the same result.
- Clean tree: `git status --short` lists nothing from `.phpstan-cache` after those runs.
- Parallel checkouts stay apart: make a second scratch copy of the branch with its own `vendor/`, outside the worktree. Run `composer analyse` in both at once with `TMPDIR` set to one new empty folder. Both report `[OK] No errors`, each has its own `.phpstan-cache/resultCache.php`, and the `TMPDIR` folder has no `phpstan/` in it. Remove the scratch copy afterwards.
- Other gates unaffected: the full gate run is green with `.phpstan-cache/` present.

**ACs met**: AC1, AC2, AC3, AC4.
