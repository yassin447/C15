# C15 – Cherry-Pick Workflow Demo

> **Objective:** Apply a precise fix from branch A to branch B using `git cherry-pick`.

## 📋 What This Demonstrates

| Step | Action |
|------|--------|
| 1 | Init clean repo on `main` |
| 2 | Create `branch-a` with multiple commits (including a hotfix) |
| 3 | Create `branch-b` from `main` (independent line) |
| 4 | Cherry-pick **only** the hotfix commit from `branch-a` onto `branch-b` |
| 5 | Verify history — the fix appears on both branches |

## 🚀 Quick Start

```bash
git clone https://github.com/Fake-Mahdi/C15.git
cd C15
go run automate.go
```

## 🌿 Branch Layout

```
main
 ├── branch-a   commit-1 ── hotfix ── commit-3
 └── branch-b   commit-b1 ── (cherry-pick of hotfix)
```

## 🍒 Cherry-Pick Explained

```bash
# Get the SHA of the commit you want
git log branch-a --oneline

# Apply it to branch-b
git checkout branch-b
git cherry-pick <SHA>
```

A cherry-pick **copies** a commit's diff and creates a **new commit** with a new SHA on the target branch.
The original commit on `branch-a` is untouched.

## 🗂 Project Structure

```
C15/
├── automate.go   # This automation script
├── hotfix.txt    # File introduced by the hotfix commit
├── feature_a.txt # File only on branch-a
├── feature_b.txt # File only on branch-b
└── README.md
```

---
*Generated autonomously – 2026-04-13*
