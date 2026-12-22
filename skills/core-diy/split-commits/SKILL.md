---
name: split-commits
description: Split working-tree changes or re-cut unpushed commits by a chosen rule, with an optional preview and an undo receipt.
disable-model-invocation: true
---

# Split commits

A split rule groups changes into slices. Each slice becomes one commit. Pass a rule, `preview`, `redo`, or a combination. For `redo`, read [Re-cut unpushed commits](REFERENCE.md#re-cut-unpushed-commits) before planning.

## Workflow

1. **Plan.** Inspect staged, unstaged, and untracked changes. Use all working-tree changes for a general split or this session’s changes for a task-end split, unless the user gives another scope. Assign each in-scope change to exactly one slice or give an exclusion reason. Draft each slice's subject and apply the [slice checks](#slice-checks) until every slice passes. Order contracts before callers. Leave out files that span slices, are only partly in scope, or have both staged and unstaged edits until the user approves what to commit and how to handle staged edits.
2. **Preview.** When requested, show commit subjects, file counts, exclusions, and any hunks that need a decision. Stop before changing Git state. After approval, recheck `HEAD`, the index, and planned changes. If anything changed, show a new preview and wait for approval.
3. **Save the restore point.** Record the branch or detached `HEAD` and its commit. Copy the index (`git rev-parse --git-path index`) to a durable location outside the working tree, or record that it was absent. If committing or verification fails, follow [Index recovery](REFERENCE.md#index-recovery).
4. **Commit.** Work in plan order. For a whole-file slice, stage its untracked paths with `git add -- <paths>`. Run `git commit -- <slice-paths>` to commit the working-tree versions. For a slice with approved hunks, follow [Commit approved hunks](REFERENCE.md#commit-approved-hunks). Finish when every planned slice has a commit.
5. **Verify and report.** Check each commit against its slice. Verify excluded changes retain their content and staged state. For `atomic`, run the narrowest relevant check at each new commit in a temporary detached worktree. Report the rule, `git log --oneline <base>..HEAD` (use the restore point for a working-tree split), and changes left out. Record the final staged diff and give the user the branch, final `HEAD`, restore point, index backup location or original absence, and [undo instructions](REFERENCE.md#index-recovery).

## Split rules

Choose the rule for the question `git log` should answer. Default to `context` when uncertain. Follow repository commit conventions in `AGENTS.md` or `CLAUDE.md`. Nest rules only when both questions matter.

| Rule | Group changes by | Use when |
| --- | --- | --- |
| `context` | Domain module named with the repo glossary. Shared contracts join the context they serve. Config and tooling form `platform`. | Reviewers own different areas. |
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
- **Mechanical stays apart.** Give formatting, renames, and generated output their own slices, so reviewers can skim them and read the logic closely. Under `atomic`, keep mechanical output with the edit it needs to build.

## Commit messages

- Use `<type>(<scope>): <subject>`. Choose `feat` for new behaviour, `fix` for a correction, `refactor` for unchanged behaviour, `test`, `docs`, or `chore` for config, tooling, or build work. Name one slice in the scope. Start the subject with a lowercase imperative verb. Limit it to 72 characters and omit the final period.
- Use the body to say why; the diff already shows what. Later agents read this history as context. Omit the body only when the subject makes the reason plain. Wrap it at 72 characters and cite the decision record or file that explains the change.
- Take the reason from the session, an issue, a decision record, or the user. If no source states it, leave it out of the message and flag the commit in the report.
- For a changed public API or schema contract, add `!` after the scope and a `BREAKING CHANGE:` line to the body. Add attribution trailers when the session requires them.
