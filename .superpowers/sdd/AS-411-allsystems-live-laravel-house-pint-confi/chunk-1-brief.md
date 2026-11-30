# Chunk 1 brief: AS-411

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


Project skills: none

Touched-test command (in the worktree): vendor/bin/pint --test && composer analyse && composer test

Report path: /Users/joshmurray/dev/agent-farm/laravel-AS-411-allsystems-live-laravel-house-pint-confi/.superpowers/sdd/AS-411-allsystems-live-laravel-house-pint-confi/chunk-1-report.md
