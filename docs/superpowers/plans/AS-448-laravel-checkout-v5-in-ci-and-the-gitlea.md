# AS-448: laravel: checkout v5 in CI and the gitleaks copy
Ticket: AS-448 @ 2026-12-02T10:55:37.789+0000

## Global Constraints

- All gates green (`bash scripts/run-gates.sh --repo laravel AS-448-laravel-checkout-v5-in-ci-and-the-gitlea`, run from the orchestrator root); CI and gitleaks workflows green on the PR. No weakened invariant, no auto-merge.
- Simplest approach: three one-line edits (two `actions/checkout@v4` → `@v5`, one header commit reference `823f402` → `2331398`). Lines-added budget: 3 changed lines. Nothing else in either workflow changes: inputs (`fetch-depth: 0`), other actions (`shivammathur/setup-php@v2`), triggers, jobs and the gitleaks version/checksum pin all stay as they are.
- Not touched: application code, any other workflow, the header's wording beyond the commit hash, making laravel run the shared required workflow (out of scope by design).
- Project skills: none

## Chunk 1: CI workflow on checkout v5

**Files**
- Modify: .github/workflows/ci.yml (line 56, the only `actions/checkout@v4` in the file → `@v5`)

**Interfaces**: consumes nothing; hands nothing to chunk 2.

**Behaviour**: the CI job checks out with actions/checkout@v5 (node24) instead of @v4 (node20); same inputs, same steps.

**Test scenarios**
- `grep -n 'actions/checkout@' .github/workflows/ci.yml` shows only `@v5` at line 56.
- CI workflow runs green on the PR (pull_request trigger).

**ACs met**: ci.yml uses actions/checkout@v5; CI green on the PR (verified at PR time).

## Chunk 2: gitleaks copy in step with ci-workflows 2331398

**Files**
- Modify: .github/workflows/gitleaks.yml (line 44 `actions/checkout@v4` → `@v5`; line 1 `(823f402).` → `(2331398).`)

**Interfaces**: consumes nothing from chunk 1.

**Behaviour**: the secret-scan job checks out with actions/checkout@v5, and the header names the shared file's commit it now mirrors. Header lines 2–5 are unchanged.

**Test scenarios**
- `grep -n 'actions/checkout@' .github/workflows/gitleaks.yml` shows only `@v5` at line 44; line 1 ends `(2331398).`.
- Body parity with the shared file prints nothing: `diff <(sed 1,4d .github/workflows/gitleaks.yml) <(gh api repos/JMWD-Platform/ci-workflows/contents/.github/workflows/gitleaks.yml --jq .content | base64 -d | sed 1,2d)` (needs a JMWD-Platform token: `GH_TOKEN=$(~/dev/JMWD-Solutions-Ltd/JMWD-AI/orchestrator/scripts/credential-helper token JMWD-Platform)`). Record the command and its empty output in the PR body. See Notes on why it is `sed 1,4d`, not the ticket's `sed 1,5d`.
- gitleaks workflow runs green on the PR.

**ACs met**: gitleaks.yml uses actions/checkout@v5 and its header names 2331398; body byte-identical to the shared file minus its 2-line header; gitleaks green on the PR.

## Notes

- Verified at laravel origin/main d7a8641 and ci-workflows main 2331398: today the only body difference is the checkout line.
- The ticket's parity check `sed 1,5d` vs `sed 1,2d` is off by one: laravel's line 5 (`#`) is the same separator line as the shared file's line 3, so that command also prints a `0a1 > #` hunk even after the fix. `sed 1,4d` vs `sed 1,2d` compares the same body and prints nothing after the change. Do not edit the header to satisfy the off-by-one command.
