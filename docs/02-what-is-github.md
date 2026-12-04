# What Is GitHub?

GitHub is a cloud platform that hosts Git repositories and adds collaboration,
review, automation, and project-management features.

Git and GitHub are related but different.

| Git | GitHub |
|---|---|
| Version-control software | Cloud collaboration platform |
| Runs locally | Runs as a hosted service |
| Creates commits and branches | Hosts remotes and pull requests |
| Works offline | Requires a network for hosted operations |
| Command: `git` | CLI command: `gh` |

## GitHub Features

- Remote Git repositories
- Pull requests and code review
- Issues and discussions
- GitHub Actions
- Releases
- Security scanning
- Project boards

## Git and GitHub CLI

Use `git` for repository operations:

```powershell
git status
git add
git commit
git push
```

Use `gh` for GitHub platform operations:

```powershell
gh auth login
gh repo view
gh pr create
gh issue list
```

There is no normal `gh commit` command. Commits are created by Git.
