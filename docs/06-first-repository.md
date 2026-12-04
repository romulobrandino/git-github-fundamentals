# Create, Clone, Commit, and Push

This lesson follows a remote-first workflow:

```text
Create on GitHub -> Clone locally -> Edit -> Stage -> Commit -> Push
```

## Clone

From the parent directory:

```powershell
Set-Location C:\Tools
gh repo clone OWNER/REPOSITORY
Set-Location .\REPOSITORY
```

Verify:

```powershell
git branch --show-current
git remote -v
git status
```

## The Complete Publish Workflow

```powershell
gh auth status
git status --short
git add -- .\docs\README.md
git diff --cached
git commit -m "docs: add documentation structure"
git push
gh repo view --web
```

## Step 1: Verify GitHub Authentication

```powershell
gh auth status
```

This confirms which GitHub account is authenticated and whether the
credentials remain valid. It does not change repository files.

## Step 2: Inspect Local Changes

```powershell
git status --short
```

Common indicators:

```text
?? file.md    Untracked file
 M file.md    Modified but not staged
M  file.md    Modified and staged
A  file.md    New file staged
 D file.md    Deleted but not staged
```

## Step 3: Stage a Selected File

```powershell
git add -- .\docs\README.md
```

Command breakdown:

```text
git                    Run Git
add                    Copy content into the staging area
--                     End command options; following values are paths
.\                     Current PowerShell directory
docs\README.md         Exact file to stage
```

The staging area contains the exact snapshot selected for the next commit.

`git add` does not:

- Upload a file
- Create a commit
- Move a file
- Delete a file

Explicit staging is safer than:

```powershell
git add .
```

`git add .` can stage unrelated or sensitive changes.

To stage several selected files:

```powershell
git add -- `
    .\docs\01-what-is-git.md `
    .\docs\02-what-is-github.md
```

To unstage without deleting local work:

```powershell
git restore --staged -- .\docs\README.md
```

## Step 4: Review the Staged Snapshot

```powershell
git diff --cached
```

This shows exactly what the next commit records.

For a short summary:

```powershell
git diff --cached --name-status
```

## Step 5: Create a Local Commit

```powershell
git commit -m "docs: add documentation structure"
```

Command breakdown:

```text
git commit     Create a commit from staged content
-m             Supply the commit message
"..."          Explain the purpose of the change
```

Only staged content enters the commit. The commit exists locally until it is
pushed.

## Step 6: Publish the Commit

```powershell
git push origin main
```

Command breakdown:

```text
git push       Send local commits
origin         Conventional name of the GitHub remote
main           Branch receiving the commits
```

If `main` already tracks `origin/main`, use:

```powershell
git push
```

## Step 7: Verify on GitHub

```powershell
gh repo view --web
```

Confirm that the expected commit and files appear.
