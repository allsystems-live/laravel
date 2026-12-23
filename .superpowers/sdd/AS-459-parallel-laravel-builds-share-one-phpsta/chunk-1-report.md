Chunk: 1
Status: complete
Started: 2026-12-23T23:49:33Z

Project skills: none

## Built

Added `/.phpstan-cache` to `.gitignore`, directly after `/.phpunit.result.cache`.

## Tests

- `git check-ignore -v .phpstan-cache` -> `.gitignore:5:/.phpstan-cache	.phpstan-cache`, exit 0.

## Prove-fail

Saved the `.gitignore` diff to the job tmp dir, ran `git checkout -- .gitignore`, and `git check-ignore -v .phpstan-cache` printed nothing with exit 1. Re-applied the patch and it matched again.

## Files

- Modified: .gitignore

## Unrequested changes and discrepancies

None.

The clean-status-after-a-real-run half of AC2 is left to chunk 2.
