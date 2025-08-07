# Test Octo Diffs

## Purpose
Testing PR diff reviews in Octo.

## Issues
Currently Octo does not use the merge base when generating a PR diff, it uses baseRefOid.
Instead it incorrectly uses the latest commit on the base branch as the merge base.
This causes the diff to include changes that are not part of the PR.

New line 1.
New line 2.
New line 3.
New line 4.
New line 5.
New line 6.
