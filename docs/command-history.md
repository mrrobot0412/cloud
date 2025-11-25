# Git Command History (Abbreviated)

```
cd /Users/amankapoor/Desktop/cloud_assignment
mkdir -p merge-conflict-demo
cd merge-conflict-demo
git init -b main
cat > README.md
cat > calculator.py
cat > .gitignore
git add .
git commit -m "chore: initial calculator setup"

# Branch 1
git checkout -b feature/add-instructions
vim README.md (update description + workflow section)
vim .gitignore (add .DS_Store)
rm .DS_Store
git add README.md .gitignore
git commit -m "docs: add workflow instructions"

# Branch 2 (from main)
git checkout main
git checkout -b feature/add-troubleshooting
vim README.md (alternate description + troubleshooting)
git add README.md
git commit -m "docs: add troubleshooting tips"

# Merges
git checkout main
git merge --no-ff feature/add-instructions -m "merge: add workflow instructions"
git merge --no-ff feature/add-troubleshooting -m "merge: add troubleshooting tips"  # conflict

# Conflict Resolution
vim README.md (combine sections)
git add README.md
git commit -m "merge: resolve README conflict"

# Documentation
mkdir -p docs
vim docs/reflective-note.md
vim docs/command-history.md
```
