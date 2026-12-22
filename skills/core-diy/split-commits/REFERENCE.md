# Split commits reference

## Re-cut unpushed commits

Follow the main workflow with these differences:

1. **Range.** The range replaces the scope table. Use the user's range. Otherwise take the commits on this branch that no remote-tracking branch contains (`git rev-list HEAD --not --remotes`). In a repository without a remote, take only this session's commits. The base is the parent of the oldest commit in the range.
2. **Stop and report** when any of these is true:
   - The index or working tree has changes, including untracked files.
   - `git branch -r --contains <commit>` lists a branch for any commit in the range.
   - The range holds a merge commit, a commit by another author, or the root commit.
3. **Snapshot.** The snapshot is `HEAD^{tree}`. The restore point is still the current `HEAD`.
4. **Plan** from `git diff <base> <snapshot>`. Read the old commit messages and carry their reasons and trailers into the slices that inherit the changes.
5. **Build** with the worktree created at the base. Compare failing checks against the base.
6. **Verify and land** as in the main workflow. With an empty left-out list, `git diff --quiet <worktree-HEAD> <restore-point>` must pass.

## Split one file

Use this when one file holds hunks for several slices.

1. Write the remaining changes to a patch: `git -C <temp-dir> diff HEAD <snapshot> -- <file>`. Add `-U0` when neighbouring edits share one hunk.
2. Keep only this slice's hunks. Apply them with `git -C <temp-dir> apply --index <patch>`, adding `--unidiff-zero` for a `-U0` patch.
3. Confirm that `git -C <temp-dir> diff --cached` shows this slice and nothing else.
4. For the last slice that touches the file, restore the whole file from the snapshot. When some of its hunks are on the left-out list, apply a patch instead.

## Undo

1. Confirm that the branch and `HEAD` still match the receipt. If newer commits exist, stop and report the restore point, because undoing would drop them from the branch.
2. Run `git reset --soft <restore-point>`.
3. Copy the index backup over the path from `git rev-parse --git-path index`.

This restores the original commits and staged state. Files in the working tree stay as they are.
