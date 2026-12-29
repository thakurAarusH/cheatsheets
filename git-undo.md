# Undo things in Git

| I want to... | Command |
|---|---|
| unstage a file but keep my edits | `git restore --staged FILE` |
| change the last commit message | `git commit --amend -m "new message"` |
| undo the last commit but keep the changes staged | `git reset --soft HEAD~1` |
| undo a commit that is already pushed | `git revert COMMIT` |
| bring back a file as it was in an older commit | `git restore --source=COMMIT FILE` |
| find a commit I lost | `git reflog` |

## Careful

- `git restore FILE` throws away edits you have not staged. Git cannot bring them back.
- `--amend` and `reset` replace commits. Use them only on commits you have not pushed. For pushed commits, use `git revert`, which adds a new commit instead.
