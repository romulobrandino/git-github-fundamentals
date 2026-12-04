# Git Identity vs. GitHub Authentication

Git commit identity and GitHub authentication solve different problems.

## Git Commit Identity

Git records an author name and email in every commit.

Set a global identity:

```powershell
git config --global user.name "YOUR NAME"
git config --global user.email "YOUR_EMAIL"
```

Check it:

```powershell
git config --global user.name
git config --global user.email
```

Use an email verified on your GitHub account or your GitHub-provided private
`noreply` address so GitHub can attribute commits to your profile.

## Repository-Specific Identity

For a different identity in one repository:

```powershell
git config user.name "YOUR NAME"
git config user.email "YOUR_EMAIL"
```

Local repository settings override global settings.

Inspect the effective values and their source:

```powershell
git config --show-origin --get user.name
git config --show-origin --get user.email
```

## GitHub Authentication

Authentication proves that GitHub permits you to clone private repositories,
push commits, create pull requests, or perform other protected actions.

Authentication does not set the author recorded in commits.

```text
Commit identity  -> Who authored the commit?
Authentication   -> Who may access GitHub?
```
