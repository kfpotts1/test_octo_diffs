# Test Octo Diffs

## Purpose
Testing PR diff reviews in Octo.

## Issues
Currently Octo does not use the merge base when generating a PR diff, it uses baseRefOid.
Instead it incorrectly uses the latest commit on the base branch as the merge base.
This causes the diff to include changes that are not part of the PR.
We need to update Octo to use the merge base for accurate diffs.
