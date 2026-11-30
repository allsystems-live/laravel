Chunk: 2
Status: complete
Started: 

Project skills: none

Built: .github/workflows/ci.yml drops laravel/pint (composer remove --dev --no-update) in the Constrain step when matrix.php is 8.2, and the Pint step has if: matrix.php != '8.2'. One why-comment added.
Tests: python3 yaml.safe_load on ci.yml -> ok; vendor/bin/pint --test -> passed; composer analyse -> OK; composer test -> OK (87 tests, 242 assertions).
Prove-fail: not applicable (CI config; proof is the PR's CI run, all five cells green with Pint skipped only on 8.2).
Files: .github/workflows/ci.yml
Unrequested changes: none. Plan discrepancies: none. Shell if-test used for the matrix.php check inside the run block.
