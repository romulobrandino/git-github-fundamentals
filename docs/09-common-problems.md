# Common Problems

## `git --status` Does Not Work

Incorrect:

```powershell
git --status
```

Correct:

```powershell
git status
```

`status` is a subcommand. `--version` is a global option.

## A Markdown Name Appears as a Directory

PowerShell mode:

```text
d----  Directory
-a---  Regular file with Archive attribute
```

This creates a directory, even though its name ends in `.md`:

```powershell
mkdir 01-what-is-git.md
```

Create a file instead:

```powershell
New-Item -ItemType File -Path "01-what-is-git.md"
```

Extensions do not determine whether an object is a file or directory.

## Git Does Not Show an Empty Directory

Git tracks files, not directories. Add a meaningful file inside the directory.

## Preview Untracked Cleanup

```powershell
git clean -nd
```

- `-n` means dry run.
- `-d` includes untracked directories.

After carefully reviewing the preview:

```powershell
git clean -fd
```

This deletion is irreversible. Do not use `git clean -fdx` unless you
specifically intend to remove ignored files too.

## File Does Not Appear in `git diff`

`git diff` does not show untracked files. Use:

```powershell
git status --short
```

## Git Does Not Know Your Identity

```powershell
git config --global user.name "YOUR NAME"
git config --global user.email "YOUR_EMAIL"
```

## Push Is Rejected

First inspect:

```powershell
git fetch --prune
git status --short --branch
git log --oneline --left-right HEAD...origin/main
```

If the remote is simply ahead and there are no unique local commits:

```powershell
git pull --ff-only
```

Do not force-push to hide a synchronization problem.

## Wrong GitHub Account

```powershell
gh auth status
```

Switch accounts deliberately:

```powershell
gh auth switch
```
