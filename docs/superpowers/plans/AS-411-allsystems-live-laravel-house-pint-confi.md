# AS-411: allsystems-live/laravel: house Pint config
Ticket: AS-411 @ 2026-11-30T00:03:17.275+0000

## Global Constraints

- All gates green before the PR: `bash scripts/run-gates.sh --repo laravel AS-411-allsystems-live-laravel-house-pint-confi` (pint-test, analyse, phpunit), run from the orchestrator root.
- No weakened invariant: Pint keeps running in CI on every cell that can install Pint 1.32.3; no test, PHPStan level or rule is relaxed. No auto-merge.
- Dev-only change: no edit to `src/`, `tests/`, `config/`, `routes/`, `resources/`, the `require` block, the README or CHANGELOG, and no package release or tag (ticket Out of scope).
- `composer.lock` stays uncommitted: it is in `.gitignore`; the local `composer update laravel/pint` only refreshes the builder's own vendor.
- Project skills: none

## Chunk 1: House pint.json and Pint ^1.32.3

**Files**
- Modify: pint.json (replaced byte for byte with SQ-90 D1)
- Modify: composer.json (require-dev `laravel/pint` `^1.27` to `^1.32.3`)

**Interfaces**
- Consumes: SQ-90 D1 as printed in the SQ-90 description (`bash scripts/lib/jira.sh issue SQ-90`). `JMWD-Platform/ci-workflows` has no `.github/templates/pint.json` on origin/main yet, so the ticket's `<template>` is the D1 block itself.
- Hands chunk 2: a composer.json whose require-dev needs Pint on PHP ^8.3.

**Behaviour**
- Write pint.json as the D1 JSON exactly: 4-space indent, `@Symfony:risky` first, remaining rule keys sorted, trailing newline. Check with `jq -c . pint.json` against `jq -c .` of the D1 block (identical, key order included) and `jq --indent 4 . pint.json | diff - pint.json` (no output).
- `composer require --dev --no-update laravel/pint:^1.32.3`, then `composer update laravel/pint`. `sort-packages` is on, so the key stays in place; confirm no other line of composer.json changed (`git diff composer.json` is one line).
- `vendor/bin/pint --test` reports 0 files. origin/main d13d8cc differs from the measured d51bcff only in `.github/CODEOWNERS`, so 0 is expected; if any file is reported, stop and report rather than restyle (the ticket asserts 0).

**Test scenarios**
- `vendor/bin/pint --version` shows 1.32.3 or later.
- `vendor/bin/pint --test` passes with no file listed.
- `composer analyse` passes; `composer test` passes (87 tests at d51bcff).

**ACs met**
- pint.json is the D1 file, byte for byte.
- composer.json require-dev has `"laravel/pint": "^1.32.3"` in place of ^1.27.
- vendor/bin/pint --test passes with no restyle.
- composer analyse and composer test pass.

## Chunk 2: Keep the PHP 8.2 CI cell installable

**Files**
- Modify: .github/workflows/ci.yml (the PHP 8.2 / Laravel 12 cell cannot install Pint 1.32.3, which requires php ^8.3.0)

**Interfaces**
- Consumes: chunk 1's composer.json.
- Hands: nothing.

**Behaviour**
- The package still supports PHP ^8.2 and the matrix keeps its 8.2 / Laravel 12 cell. Without a change, that cell's `composer update` fails because no laravel/pint release matching ^1.32.3 allows PHP 8.2.
- In the "Constrain to Laravel" step, when `matrix.php == '8.2'`, also run `composer remove --dev --no-update laravel/pint` before the update. Give the Pint step `if: matrix.php != '8.2'`. PHPStan and PHPUnit still run on 8.2; Pint still runs on the four 8.3/8.4 cells.
- Add one comment line above the change saying why (Pint ^1.32.3 needs PHP 8.3, house style per SQ-90), in the file's existing comment style.

**Test scenarios**
- The workflow parses (`yq . .github/workflows/ci.yml` or `python3 -c 'import yaml,sys;yaml.safe_load(open(sys.argv[1]))'`), and the `if:` expression uses the same quoted string form as the matrix (`'8.2'`).
- `composer show -a laravel/pint 1.32.3` lists `php ^8.3.0`, which is why the 8.2 cell drops Pint. The proof is the PR's CI run: all five cells green, with Pint skipped only on PHP 8.2 / Laravel 12.

**ACs met**
- composer analyse and composer test pass (keeps CI's PHPStan and PHPUnit running on every supported PHP version).

## Notes

- Ticket correction: its Context says "CI's static job uses the template defaults (Pint and PHPStan) from the repo root". On laravel the required JMWD / PHP workflow does not run (public repo; PR #7's checks are only the five `ci.yml` cells and gitleaks). `.github/ci/php.json` exists but the CI of record is the repo's own `.github/workflows/ci.yml`, which runs `vendor/bin/pint --test` in every cell.
- Ticket correction: SQ-90 states "Every repo in scope requires PHP ^8.3 or higher"; laravel requires `php ^8.2` and CI tests 8.2. Chunk 2 is the minimal fix that keeps the stated support. Dropping 8.2 support instead would be a product change, not planned here.
- The ticket asks for one commit; the plan has two chunks because chunk 2 is the CI fallout. They may land as one or two commits; the PR is still one.
- `.github/**` is code-owned by Josh (AS-417), so chunk 2 makes this PR need his review.
