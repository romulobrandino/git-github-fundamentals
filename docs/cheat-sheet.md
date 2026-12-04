# Git and GitHub Cheat Sheet

## Verify Tools

```powershell
git --version
gh --version
```

## Identity

```powershell
git config --global user.name
git config --global user.email
git config --show-origin --get user.email
```

## Authentication

```powershell
gh auth login --web --git-protocol https
gh auth status
gh auth setup-git
```

## Inspect

```powershell
git status
git status --short --branch
git diff
git diff --cached
git log --oneline --decorate -10
git remote -v
```

## Stage and Commit

```powershell
git add -- <path>
git restore --staged -- <path>
git commit -m "type: describe the change"
```

## Synchronize

```powershell
git fetch --prune
git pull --ff-only
git push
```

## GitHub

```powershell
gh repo view --web
gh pr create --fill
gh pr status
```

## Cleanup Preview

```powershell
git clean -nd
```

Run destructive cleanup only after reviewing the preview.
