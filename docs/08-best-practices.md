# Best Practices

## Before Changing Files

- Confirm the repository path.
- Run `git status`.
- Fetch remote history.
- Understand the current branch.

## While Working

- Keep changes focused.
- Never store secrets in the repository.
- Use `.gitignore` for generated or machine-specific files.
- Review `git diff` frequently.
- Do not mix unrelated work in one commit.

## Before Committing

- Stage explicit files.
- Review `git diff --cached`.
- Confirm no credentials or private data are staged.
- Use a clear commit message.

Example:

```text
docs: explain Git staging area
fix: correct installation command
chore: update repository configuration
```

## Before Pushing

- Run `git fetch --prune`.
- Check ahead and behind status.
- Do not force-push shared branches.
- Prefer a feature branch and pull request for substantial changes.

## Security

Never commit:

- Passwords
- Personal access tokens
- Private keys
- Cloud credentials
- Customer data
- Connection strings
- `.env` files containing secrets

If a secret is committed, deleting the visible line is not enough because it
remains in Git history. Revoke or rotate it immediately.
