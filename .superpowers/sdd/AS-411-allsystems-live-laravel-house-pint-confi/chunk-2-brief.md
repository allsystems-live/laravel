# Chunk 2 brief: AS-411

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


Project skills: none

Touched-test command (in the worktree): python3 -c 'import yaml,sys;yaml.safe_load(open(sys.argv[1]))' .github/workflows/ci.yml && vendor/bin/pint --test && composer analyse && composer test

Report path: /Users/joshmurray/dev/agent-farm/laravel-AS-411-allsystems-live-laravel-house-pint-confi/.superpowers/sdd/AS-411-allsystems-live-laravel-house-pint-confi/chunk-2-report.md
