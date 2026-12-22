---
name: split-commits
description: Split working-tree changes or re-cut unpushed commits into checked, single-reason commits that later agents can learn from. Commits only the changes the user put in scope and leaves an undo receipt.
disable-model-invocation: true
---

# Split commits

Turn finished work into history that a later agent can read as context. A split rule groups changes into slices. Each slice becomes one commit.

Run unattended inside the [scope](#scope): decide, act, and report each decision. Build the commits in a temporary worktree, so the user's branch, index, and files stay untouched until the finished history lands. Pushing stays with the user.

Arguments, all optional: a split rule, a scope (paths, a description, or `all`), `preview`, or `redo`. For `redo`, read [Re-cut unpushed commits](REFERENCE.md#re-cut-unpushed-commits) first.

## Scope

Commit only changes the user asked for. Take the first row that applies:

| Situation | Commit |
| --- | --- |
| The user named paths or described the changes | Those changes |
| The user said `all` | Every change in the working tree |
| This session made changes | This session's changes |
| None of the above | Nothing yet: [preview](#workflow) every change and wait for the user's go |

Every other change goes on the [left-out list](#left-out-list), even when it shares a file with a change in scope. When it is unclear who made a change, leave it out.

## Workflow

1. **Snapshot.** Work from the repository root. Stop and report if a merge, rebase, cherry-pick, or revert is in progress. Record the branch and `HEAD` as the restore point. Copy the index (`git rev-parse --git-path index`) to a temporary file, then run `git add -A` and `git write-tree` with `GIT_INDEX_FILE` set to that copy. The resulting tree is the snapshot: every change as the files stand now, whether or not it was staged.
2. **Plan.** Read `git diff <restore-point> <snapshot>`. Set the [scope](#scope). Pick the [split rule](#split-rules). Assign every hunk to one slice or to the [left-out list](#left-out-list), draft each message, and apply the [slice checks](#slice-checks) until every slice passes. Order contracts before callers.
3. **Preview, when requested or when the scope needs the user's go.** Show the rule, messages, files per slice, and left-out list, then stop. When the user says go, start again from step 1 with the previewed changes as the scope.
4. **Build.** Create the worktree with `git worktree add --detach <temp-dir> <restore-point>`. For each slice in order:
   1. Load whole files with `git -C <temp-dir> restore --source=<snapshot> --staged --worktree -- <paths>`. This also applies deletions and both sides of a rename. For a file shared between slices, follow [Split one file](REFERENCE.md#split-one-file).
   2. Run the [slice's check](#check-each-slice), then commit in the worktree.
5. **Verify.** `git diff <worktree-HEAD> <snapshot>` must show the left-out list and nothing else. A commit hook's own rewrite is the one allowed difference; name those files in the report. Fix any other difference in the worktree before landing.
6. **Land.** Confirm the branch and `HEAD` still match the restore point. Copy the current index to `<git-dir>/split-commits/<restore-point>.index`. Run `git reset <worktree-HEAD>`, which moves the branch and leaves every file in place. Remove the worktree with `git worktree remove --force <temp-dir>`.
7. **Report.** Give the rule and why it fits, `git log --oneline` for the new commits, joined slices, check results, commits whose reason was not recorded, and the left-out list. Close with the receipt: branch, restore point, new `HEAD`, index backup path, and [undo steps](REFERENCE.md#undo).

If a step before landing cannot be completed, remove the worktree and report the cause. The user's repository is still as it was.

## Split rules

Use the rule the user names. Otherwise choose the one that best fits the diff and the question `git log` should answer. Fall back to `context` when several fit equally. Follow repository commit conventions in `AGENTS.md` or `CLAUDE.md`. Nest rules only when both questions matter.

| Rule | Group changes by | Use when |
| --- | --- | --- |
| `context` | Domain module named with the repo glossary. Shared contracts join the context they serve. Config and tooling form `platform`. | Changes span different domain areas. |
| `kind` | Type of edit or rule applied, such as a factual correction or a security fix. | The risk sits in one kind of edit. |
| `layer` | Workspace project, ordered from libraries to apps to end-to-end suites. | Changes build on lower layers. |
| `feature` | User-visible capability across layers. | Each capability can ship on its own. |
| `refactor-first` | Behaviour-preserving cleanup, then the behaviour change. | A fix needs cleanup first. |
| `mechanical` | Script or codemod output, then hand edits. | Generated edits need manual fixes. |
| `atomic` | Smallest step that builds and passes its tests. | `git bisect` matters. |

## Slice checks

These hold under every split rule:

- **One reason.** A slice exists for one reason, however many files it touches. A refactor, a feature, and a fix are three slices, even inside one file.
- **One-line test.** Describe the slice in one sentence. If the sentence needs "and" to join two reasons, split the slice.
- **Tests travel with their code.** Put a test in the slice whose behaviour it proves. A suite that covers several slices goes with the last one it needs.
- **Mechanical stays apart.** Give formatting, renames, and generated output their own slices, so readers can skim them and read the logic closely.
- **Working beats separate.** Join slices that share a line or that only work together.

## Check each slice

Run the narrowest build, type check, or test that covers the slice, inside the worktree. Install or link ignored dependencies there when the check or a commit hook needs them. Slices with nothing executable, such as prose, need no check.

A slice is broken when it fails a check that passes on the full snapshot and did not already fail on the restore point. Join it with the later slice it depends on and check again. When the full snapshot fails too, the fault is in the work itself: commit the slice and report the failure.

## Left-out list

Leave these in the working tree and report each with its reason:

- Secrets, credentials, and local environment files.
- Debug leftovers, build output, scratch files, and personal settings.
- Changes outside the scope.

## Commit messages

```text
fix(auth): reject expired refresh tokens

Expired tokens passed because the expiry check ran after rotation.

Rejected: checking in middleware, it lacks the token record
Constraint: rotation must stay in one transaction
Tested: auth.test.ts
```

- **Subject:** `<type>(<scope>): <subject>`. Choose `feat` for new behaviour, `fix` for a correction, `refactor` for unchanged behaviour, `test`, `docs`, or `chore` for config, tooling, or build work. Name one slice in the scope. Start with a lowercase imperative verb, stay within 72 characters, and omit the final period.
- **Body:** say why; the diff already shows what. Use exact symbol names and error text so `git log --grep` finds them. Omit it only when the subject makes the reason plain. Wrap at 72 characters.
- **Trailers:** add each only when it carries a fact. `Rejected:` names an approach that was tried or ruled out, and why. `Constraint:` names a limit the code does not show. `Tested:` names a check that ran and passed on this slice. `Refs:` cites an issue or decision record. Keep all trailers, including session attribution, in one final block, and indent continuation lines.
- **Source:** take reasons from the session, code comments, issues, and decision records. When none states the reason, write `Reason not recorded.` as the body, so a later agent knows it is a gap.
- **Breaking change:** for a changed public API or schema contract, add `!` after the scope and a `BREAKING CHANGE:` line to the body.
