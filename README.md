# Merge Conflict Demo

This repository hosts a tiny Python calculator that demonstrates how to branch, merge, and resolve conflicts with Git end to end.

## Setup

```bash
python3 calculator.py
```

## Workflow Demo

1. Create a feature branch with `git checkout -b feature/name`.
2. Make and commit changes locally.
3. Merge the branch through a pull request or `git merge`.
4. Repeat on a second branch that edits the same line to trigger a conflict.

## Troubleshooting

- If `python3` points to Python 2 on your system, run `python` instead.
- Use `python3 -m venv .venv` to isolate dependencies if you later expand the app.
