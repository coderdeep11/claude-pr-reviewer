# Re-review

For a branch or PR with an earlier review. The earlier head is the one that review read (step 1c).

## What to read

- **Same head:** say it is already reviewed and stop.
- **The earlier head is not an ancestor of the new head** (`git merge-base <earlier> <head>` does not print it): the branch was rewritten. Do a first review from step 2.
- **You cannot tell which head the earlier review read,** such as a file with no **Reviewed** line. Do a first review from step 2.
- **The new commits change the approach, or change more lines than the earlier review covered.** Do a first review from step 2.
- **Otherwise, review only the new commits.** List them with `git log --first-parent <earlier>..<head>` and read each with `git show`. For a merge from the base branch, `git show` prints only the conflict resolutions, and only those are the author's work.

## What to do

1. Mark each earlier comment fixed, answered, or still open, with the `file:line` at the head that shows it. Check each fix as a bug fix (step 2).
2. Run steps 2 to 5 on the new commits alone, including the callers of what they change. The type comes from the new commits, not from the whole PR.
3. Carry over the earlier **Ticket** and **Claims checked** lines for code the new commits do not touch, and check the others again.
4. Keep a still-open comment in the new file, unless it is already posted on the PR. Under the recommendation, add one line: which earlier comments are resolved and which are open.
5. Read every file the earlier **Coverage** line says was skimmed or not opened, if the new commits touch it or call into it.

A first review done for one of these reasons still marks each earlier comment as in step 1.

Anchors still come from the whole PR's `<base>...<head>`.
