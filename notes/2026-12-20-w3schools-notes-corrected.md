# W3Schools Git Notes (Corrected - 2026-12-20)
- Delete branch: `git branch -d <branch>` (or `-D` to force)
- Restore working tree: `git restore .` (prefer over `git checkout -- .`)
- Hard reset (destructive): `git reset --hard <commit-hash>`
- Line-range blame: `git blame -L <start>,<end> -e <file>`
- Squash merge: `git merge --squash <branch>` then `git commit -m "..."`
- Stash with untracked files: `git stash push -u -m "..."`
- Push tags explicitly: `git push origin <tag>` or `git push origin --tags`
