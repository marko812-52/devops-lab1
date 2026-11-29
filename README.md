# DevOps Lab 1 — Python project with uv and a Git/PR workflow

A minimal lab project: a small Python program (`main.py` calls `calculate_sum` from `lib.py`)
used to practise setting up a project with **uv** and working with **Git branches and pull requests**.

## What it shows

- Project scaffolding with `uv init`: `pyproject.toml`, `.python-version`, `uv.lock`, `.gitignore`.
- Splitting code into modules (`main.py` → `lib.py`).
- Git workflow: work on a feature branch, push it, open a pull request, review and merge into `main`.

## Requirements

- [uv](https://docs.astral.sh/uv/getting-started/installation/) — it installs the Python version
  from `.python-version` (3.15) automatically.
- Git.

## How to run

```bash
git clone https://github.com/marko812-52/devops-lab1.git
cd devops-lab1
uv run main.py
```

Expected output:

```
Результат 10 та 5 дорівнює: 15
```

## Git / PR process used in this lab

1. Create a branch from `main`: `git switch -c feature/update`.
2. Commit small, focused changes with clear messages.
3. Push the branch: `git push -u origin feature/update`.
4. Open a pull request into `main` on GitHub and review the diff.
5. Merge the pull request (see PR #1) and update the local `main`: `git switch main && git pull`.

## Project structure

```
.
├── main.py          # entry point
├── lib.py           # calculate_sum(a, b)
├── pyproject.toml   # project metadata (uv)
├── uv.lock          # locked dependencies
└── .python-version  # Python version for uv
```
