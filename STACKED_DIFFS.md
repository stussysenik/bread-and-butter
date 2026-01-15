# Stacked Diffs: Ship Faster with Smaller PRs

Stacked diffs let you work on dependent features without waiting for PR reviews. Each "stack" is a chain of branches where each builds on the previous.

## Quick Start (30 seconds)

```bash
# You're on main, start your first PR
git checkout -b feature/auth-types
# ... make changes ...
git add . && git commit -m "Add auth types"
git push -u origin feature/auth-types

# Stack another PR on top (don't switch to main!)
git checkout -b feature/auth-api
# ... make changes that depend on auth-types ...
git add . && git commit -m "Add auth API using new types"
git push -u origin feature/auth-api
```

## The Core Workflow

### 1. Create a Stack

```bash
main
  └── feature/auth-types      # PR #1
        └── feature/auth-api  # PR #2 (depends on #1)
              └── feature/auth-ui  # PR #3 (depends on #2)
```

Each branch is created from the previous branch, not from `main`.

### 2. Create PRs with Correct Base Branches

**This is the key step most people miss.**

```bash
# PR #1: base is main (normal)
gh pr create --base main --head feature/auth-types

# PR #2: base is feature/auth-types (NOT main!)
gh pr create --base feature/auth-types --head feature/auth-api

# PR #3: base is feature/auth-api
gh pr create --base feature/auth-api --head feature/auth-ui
```

Setting the correct base branch means GitHub only shows the diff for *that specific PR*, not the cumulative changes.

### 3. After PR #1 is Merged → Rebase the Stack

When `feature/auth-types` merges into `main`:

```bash
# Update main
git checkout main && git pull

# Rebase PR #2 onto main
git checkout feature/auth-api
git rebase main
git push --force-with-lease

# Update PR #2's base branch on GitHub
gh pr edit feature/auth-api --base main

# Rebase PR #3 onto the updated PR #2
git checkout feature/auth-ui
git rebase feature/auth-api
git push --force-with-lease
```

## Common Operations

### Add commits to a branch mid-stack

```bash
git checkout feature/auth-api
# ... make changes ...
git add . && git commit -m "Fix auth API edge case"
git push

# Rebase everything above it
git checkout feature/auth-ui
git rebase feature/auth-api
git push --force-with-lease
```

### Insert a new PR into the middle of a stack

```bash
# Currently: main → auth-types → auth-ui
# Want: main → auth-types → auth-api → auth-ui

git checkout feature/auth-types
git checkout -b feature/auth-api
# ... make changes ...
git add . && git commit -m "Add auth API"
git push -u origin feature/auth-api

# Rebase auth-ui onto the new branch
git checkout feature/auth-ui
git rebase feature/auth-api
git push --force-with-lease

# Update PRs
gh pr create --base feature/auth-types --head feature/auth-api
gh pr edit feature/auth-ui --base feature/auth-api
```

### Resolve rebase conflicts

```bash
git rebase feature/auth-types
# If conflicts occur:
# 1. Fix conflicts in your editor
# 2. Stage the fixes
git add .
# 3. Continue
git rebase --continue
# 4. Force push
git push --force-with-lease
```

## Cheat Sheet

| Action | Command |
|--------|---------|
| Start new stack | `git checkout main && git checkout -b feature/first` |
| Add to stack | `git checkout -b feature/second` (from current branch) |
| Create stacked PR | `gh pr create --base <parent-branch> --head <current-branch>` |
| After parent merges | `git rebase main && git push --force-with-lease` |
| Update PR base | `gh pr edit <branch> --base <new-base>` |
| Sync child branches | `git checkout <child> && git rebase <parent> && git push --force-with-lease` |

## Best Practices

1. **Keep PRs small** — 200-400 lines max. Easier to review, less conflict pain.

2. **Use descriptive branch names** — Include the stack order if helpful: `1-auth-types`, `2-auth-api`, `3-auth-ui`.

3. **Always use `--force-with-lease`** — Never `--force`. It prevents overwriting teammates' work.

4. **Merge from bottom up** — Always merge the base PR first. GitHub will auto-update the diff of child PRs.

5. **Communicate in PR descriptions** — Add "Part of stack: #1 → #2 → **#3**" to help reviewers.

## Troubleshooting

### "This branch has conflicts that must be resolved"

Your stack is out of sync. Rebase from the bottom up:

```bash
git checkout feature/auth-types && git rebase main && git push --force-with-lease
git checkout feature/auth-api && git rebase feature/auth-types && git push --force-with-lease
git checkout feature/auth-ui && git rebase feature/auth-api && git push --force-with-lease
```

### PR shows too many changes

You set the wrong base branch. Fix it:

```bash
gh pr edit feature/auth-api --base feature/auth-types
```

### Accidentally based PR on main instead of parent

```bash
# Fix the base branch
gh pr edit feature/auth-api --base feature/auth-types

# The PR diff will now only show changes specific to auth-api
```

## Why Stacked Diffs?

- **Unblock yourself** — Don't wait for reviews to start the next feature
- **Smaller PRs** — Reviewers see 200 lines, not 2000
- **Logical commits** — Each PR is a coherent unit of work
- **Faster iteration** — Ship incremental value continuously
