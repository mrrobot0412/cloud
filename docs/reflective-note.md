# Reflective Note: Intentional Merge Conflict Exercise

## Project Overview
I chose a minimal Python calculator as the vehicle for exploring distributed version control. The tiny scope keeps the focus on Git behaviors rather than application complexity. The repository begins with a single `main` branch, then diverges into two feature branches that both change the same descriptive sentence in `README.md`. This deliberate overlap guarantees a conflict when both branches eventually return to `main`.

## Repository Setup
1. `git init -b main` inside `merge-conflict-demo` created the local repository.
2. Added `.gitignore`, `README.md`, and `calculator.py`, followed by `git add .` and `git commit -m "chore: initial calculator setup"`.
3. Created the first feature branch with `git checkout -b feature/add-instructions` to document a Git workflow walkthrough.
4. After editing `README.md` and `.gitignore`, I committed the changes with `git commit -m "docs: add workflow instructions"`.

## Intentionally Creating the Conflict
1. Returned to main: `git checkout main`.
2. Cut a second branch without the first branch's changes: `git checkout -b feature/add-troubleshooting`.
3. Edited the same descriptive line in `README.md`, but with alternate wording, and added a troubleshooting section. Committed via `git commit -m "docs: add troubleshooting tips"`.
4. Merged the first branch into `main`: `git merge --no-ff feature/add-instructions -m "merge: add workflow instructions"`. This fast-forward-free merge kept the branch history obvious.
5. Attempted to merge the second branch: `git merge --no-ff feature/add-troubleshooting -m "merge: add troubleshooting tips"`, which triggered the expected conflict.

## Conflict Resolution Steps
1. Ran `git status` to confirm `README.md` was the only conflicted file.
2. Opened the file and examined the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`). The top half captured the workflow instructions from the first branch; the bottom half captured the troubleshooting content from the second branch.
3. Crafted a combined resolution by keeping both sections: a blended opening sentence plus separate "Workflow Demo" and "Troubleshooting" sections.
4. Saved the resolved file, staged it (`git add README.md`), and completed the merge with `git commit -m "merge: resolve README conflict"`.
5. Verified a clean working tree using `git status` and inspected history with `git log --graph --oneline --decorate --all` to ensure the merges were recorded.

## Lessons Learned
- Conflict markers clearly show which branch contributed each block, making it easier to reason about the desired final text.
- Merging one branch before another is an effective way to demonstrate how divergent histories interact, even in a single-developer setting.
- Writing down exact commands and observations during the process provides ready-made documentation for reports or incident retrospectives.
- Keeping branches focused (documentation vs. troubleshooting) simplified the final resolution because the intent of each change set was obvious.
- The exercise highlighted the importance of communicating decisions in commit messages; merge commits now serve as a readable timeline of the conflict lifecycle.

## Next Steps (GitHub & Screenshots)
1. Create a GitHub repository (e.g., `intentional-merge-conflict-demo`):
   ```bash
   gh repo create username/intentional-merge-conflict-demo --public --source=. --remote=origin --push
   ```
   If `gh` is unavailable, manually create the repo on GitHub, then run `git remote add origin git@github.com:username/intentional-merge-conflict-demo.git` followed by `git push -u origin main`.
2. Capture screenshots of:
   - The failed merge with conflict markers (terminal + editor view).
   - `git status` showing unresolved paths.
   - The resolved file and final `git log --graph` output.
3. Add the screenshots to `docs/screenshots/` and reference them in the README or this note to complete the submission package.
