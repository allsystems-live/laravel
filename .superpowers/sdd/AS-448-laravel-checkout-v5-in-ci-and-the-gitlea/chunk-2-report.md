Chunk: 2
Status: complete
Started: 2026-12-02T10:59:00Z

Project skills: none

Built: .github/workflows/gitleaks.yml line 1 hash 823f402 -> 2331398, line 44 actions/checkout@v4 -> @v5. Nothing else changed.

Checks (workflow-only change, no PHPUnit):
- `grep -n 'actions/checkout@' .github/workflows/gitleaks.yml` -> `44:      - uses: actions/checkout@v5` only; line 1 ends `(2331398).`
- Parity: `diff <(sed 1,4d .github/workflows/gitleaks.yml) <(gh api repos/JMWD-Platform/ci-workflows/contents/.github/workflows/gitleaks.yml --jq .content | base64 -d | sed 1,2d)` (GH_TOKEN from credential-helper token JMWD-Platform) -> empty output, exit 0.

Prove-fail: n/a (no test code). Before the edit the only body difference was the checkout line.
Files: .github/workflows/gitleaks.yml
Unrequested changes: none. Plan discrepancies: none (brief's sed 1,4d note followed).
