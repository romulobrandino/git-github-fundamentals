# Daily Git Workflow

Start by synchronizing your knowledge of the remote repository.

```powershell
git fetch --prune
git status --short --branch
```

`fetch` downloads remote history but does not modify working files.

## Inspect Before Editing

```powershell
git branch --verbose --verbose
git log --oneline --decorate -5
```

## Review Changes

Unstaged changes:

```powershell
git diff
```

Staged changes:

```powershell
git diff --cached
```

Untracked files appear in:

```powershell
git status --short
```

Ignored files appear in:

```powershell
git status --short --ignored
```

## Compare Local and Remote Commits

Local commits not on GitHub:

```powershell
git log --oneline origin/main..HEAD
```

GitHub commits not local:

```powershell
git log --oneline HEAD..origin/main
```

## Safely Update

When the local branch has no unique commits:

```powershell
git pull --ff-only
```

`--ff-only` prevents Git from creating an unexpected merge commit.

If local and remote both contain new commits, stop and review the divergence.
Do not use force push as a shortcut.

## Publish Selected Work

```powershell
git status --short
git add -- <selected-path>
git diff --cached
git commit -m "type: explain the change"
git push
```
