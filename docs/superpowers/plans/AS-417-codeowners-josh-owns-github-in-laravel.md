# AS-417: CODEOWNERS: Josh owns .github in laravel
Ticket: AS-417 @ 2026-11-28T21:46:18.590+0000

## Global Constraints

- All gates green: `bash scripts/run-gates.sh --repo laravel AS-417-codeowners-josh-owns-github-in-laravel` from the orchestrator root (pint-test, analyse, phpunit); no weakened invariant; no auto-merge.
- Exactly one file changes: the new `.github/CODEOWNERS`. Lines-added budget: 2. No edits to `.github/workflows/*`, `.github/ci/php.json`, README, CHANGELOG or any code.
- The CODEOWNERS pattern `CODEOWNERS` stays unanchored on purpose (Josh, 2026-11-28, "keep it"); do not change it to `/.github/CODEOWNERS`.
- Out of scope: the enterprise ruleset that enforces code-owner review (AI-150).
- Project skills: none

## Chunk 1: Add .github/CODEOWNERS

Files:
- Create: .github/CODEOWNERS

Interfaces: consumes nothing; hands chunk 2 the committed file on the build branch.

Behaviour: create `.github/CODEOWNERS` with exactly these two lines and a trailing newline, nothing else (no comments, no blank lines):

```
/.github/ @joshmurrayeu
CODEOWNERS @joshmurrayeu
```

Test scenarios:
- `cat .github/CODEOWNERS` shows exactly the two lines; `git diff --stat origin/main` shows one file, 2 insertions.
- Full gates pass unchanged (the file touches no PHP).

ACs met: AC 1 (file content), AC 3 (no other file changes).

## Chunk 2: Verify GitHub parses the file

Files:
- Test: .github/CODEOWNERS

Interfaces: consumes the pushed build branch from chunk 1.

Behaviour: no file changes. After the branch is pushed, check GitHub's CODEOWNERS parser against the branch: `GH_TOKEN=$(~/dev/JMWD-Solutions-Ltd/JMWD-AI/orchestrator/scripts/credential-helper token allsystems-live) gh api "repos/allsystems-live/laravel/codeowners/errors?ref=build/AS-417-codeowners-josh-owns-github-in-laravel"` must return `{"errors":[]}`. If it reports an unknown owner, stop and report it rather than editing the owner.

Test scenarios:
- codeowners/errors on the build branch returns an empty errors array.
- `gh api "repos/allsystems-live/laravel/contents/.github/CODEOWNERS?ref=build/AS-417-codeowners-josh-owns-github-in-laravel"` returns the file.

ACs met: AC 2 (checked on the branch; the same call on main is the post-merge check in the PR body).

## Notes

- The ticket holds one 2-line file; the second chunk exists only to meet the 2-chunk minimum and carries the parser check, not code.
- Verified on origin/main d51bcff: `.github/` holds only `ci/php.json`, `workflows/ci.yml`, `workflows/gitleaks.yml`; no CODEOWNERS in `.github/`, root or `docs/`.
