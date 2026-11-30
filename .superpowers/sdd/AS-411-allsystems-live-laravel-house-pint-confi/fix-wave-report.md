Chunk: fix-wave
Status: complete
Started: 

Project skills: none

Built: MINOR-1 removed the ticket key from the ci.yml:69 comment; MINOR-2 README.md:67 now says development needs PHP 8.3-8.4 (Pint needs 8.3, package supports 8.2). Runtime row untouched.
Tests: ci.yml parses as YAML; run-gates.sh --repo laravel <slug> --only test -> OK (87 tests, 242 assertions).
Prove-fail: not applicable (comment and docs only).
Files: .github/workflows/ci.yml, README.md
Unrequested changes: none. Plan discrepancies: none.
