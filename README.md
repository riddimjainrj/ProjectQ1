\# Advanced Git Practical – ProjectQ1



\## Repository Overview

This repository demonstrates practical Git and GitHub operations, including version control, selective staging, commits, stash management, conflict resolution, file removal, and revert operations.



\*\*Repository:\*\* https://github.com/riddimjainrj/ProjectQ1



\## Assignment Objectives



\### 1. Staging and Unstaging

\- Modified `initial.txt` and `b2\_file.txt`.

\- Created `challenge.txt`.

\- Staged changes using `git add .`.

\- Unstaged `challenge.txt` using `git reset HEAD`.

\- Used `git add -p` to selectively stage changes in `initial.txt`.



\### 2. Commit and Stash

\- Committed selectively staged changes.

\- Saved remaining staged and unstaged changes using `git stash`.

\- Created an independent modification to demonstrate a stash conflict.

\- Applied the stash using `git stash pop`.

\- Manually resolved the conflict and committed the result.



\### 3. File Removal and Revert

\- Removed `challenge.txt` using `git rm`.

\- Committed the deletion.

\- Used `git revert` to reverse the deletion commit.

\- Verified that `challenge.txt` was restored.



\## Git Commands Demonstrated



```bash

git status

git diff

git diff --staged

git add .

git reset HEAD

git add -p

git commit

git stash

git stash list

git stash pop

git stash drop

git rm

git revert

git log --oneline

git push origin main

```



\## Pull Requests



\- \[PR #1 – Branch g1 merged into main](https://github.com/riddimjainrj/ProjectQ1/pull/1)

\- \[All Project Pull Requests](https://github.com/riddimjainrj/ProjectQ1/pulls)



\## Conclusion



This practical demonstrates the use of Git for managing staged and unstaged changes, maintaining commit history, handling stash conflicts, removing files, and safely reverting commits.

