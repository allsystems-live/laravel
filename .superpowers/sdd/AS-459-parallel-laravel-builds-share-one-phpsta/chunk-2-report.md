Chunk: 2
Status: complete
Started: 2026-12-23T23:50:11Z

Project skills: none

## Built

`phpstan.neon` now sets `tmpDir: .phpstan-cache` (with a one-line why comment) under `parameters`, after `treatPhpDocTypesAsCertain`.

## Tests

- `composer analyse` -> `[OK] No errors`; `.phpstan-cache/resultCache.php` exists.
- `vendor/bin/phpstan analyse --memory-limit=512M -vv` -> `Result cache restored. 0 files will be reanalysed.`, `[OK] No errors`.
- `git status --short` listed nothing from `.phpstan-cache`.
- Parallel: `composer analyse` run at once in the worktree and in a scratch copy (rsync with its own `vendor/`, no `.git`) under `/tmp/laravel/AS-459/`, with `TMPDIR` set to a new empty folder. Both `[OK] No errors`, each had its own `.phpstan-cache/resultCache.php`, the `TMPDIR` folder was empty. Scratch copy removed.
- `bash scripts/run-gates.sh --repo laravel AS-459-parallel-laravel-builds-share-one-phpsta` with `.phpstan-cache/` present -> passed: pint-test, analyse, phpunit (87 tests, 242 assertions); gates GREEN.

## Prove-fail

Saved the `phpstan.neon` diff to a patch, ran `git checkout -- phpstan.neon` (copied to the scratch copy too), removed the worktree cache and ran the same parallel scenario: both passed, but neither checkout had `.phpstan-cache/resultCache.php` and the `TMPDIR` folder held a shared `phpstan/`. Re-applied the patch and the scenario passed as above.

## Files

- Modified: phpstan.neon

## Unrequested changes and discrepancies

- No unrequested changes.
- The full gate run was done in this chunk because the brief's "Other gates unaffected" scenario asks for it, although the implementer default leaves it to branch end.
