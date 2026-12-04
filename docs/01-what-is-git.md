# What Is Git?

Git is a distributed version-control system. It records changes to files so
you can review history, compare versions, create branches, and collaborate
without losing earlier work.

Git works locally. You can create commits without GitHub or an internet
connection.

## Why Use Git?

- Track who changed what and why
- Restore earlier versions
- Develop features in isolated branches
- Review changes before saving them permanently
- Collaborate without overwriting another person's work

## The Four Locations

```text
Working directory
      |
      | git add
      v
Staging area
      |
      | git commit
      v
Local repository
      |
      | git push
      v
Remote repository, such as GitHub
```

### Working Directory

The files you currently see and edit.

### Staging Area

The exact snapshot selected for the next commit. It is also called the index.

### Local Repository

The commits stored in the hidden `.git` directory on your computer.

### Remote Repository

A copy hosted elsewhere, commonly on GitHub.

## Essential Terms

| Term | Meaning |
|---|---|
| Repository | A project and its Git history |
| Commit | A saved snapshot |
| Branch | An independent line of development |
| `HEAD` | The currently checked-out commit |
| Remote | A named connection to another repository |
| `origin` | Conventional name for the cloned remote |
| Clone | Create a local copy of a remote repository |
| Push | Send local commits to a remote |
| Fetch | Download remote history without changing your files |
| Pull | Fetch and integrate remote history |

## Check Git

```powershell
git --version
```

Notice the syntax:

```powershell
git --version  # Global option
git status     # Git subcommand
```

`git --status` is invalid because `status` is a subcommand, not a global
option.
