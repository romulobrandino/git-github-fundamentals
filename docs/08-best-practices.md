# Best Practices

## Before Changing Files

- Stay in the repository root before creating or moving files.
- Confirm the repository path with `Get-Location`.
- Run `git status`.
- Fetch remote history.
- Understand the current branch.

## Repository Organization

- Keep lesson files flat inside `docs/`.
- Do not create a separate subdirectory for every lesson at this project size.
- Use consistent lowercase, hyphenated filenames.
- Use numbered lesson names to preserve the intended reading order.

Examples:

```text
docs/01-what-is-git.md
docs/02-what-is-github.md
docs/03-installation.md
```

## Creating Files

- Avoid `-Force` when creating files because accidental overwrites are easier
  to miss.
- Remember that `mkdir` creates a directory, even when its name ends in `.md`.
- Add useful content before committing instead of committing empty
  placeholders.
- Verify new objects with `Get-ChildItem` and `git status --short`.

## While Working

- Keep changes focused.
- Never store secrets in the repository.
- Use `.gitignore` for generated or machine-specific files.
- Review `git diff` frequently.
- Remember that `git diff` does not display the contents of untracked files.
- Open new files in Visual Studio Code to review them before staging.
- Do not mix unrelated work in one commit.

## Staging and Committing

- Review changes before staging.
- Stage specific files rather than staging everything automatically.
- After staging, use `git diff --cached` to review the exact snapshot that will
  enter the commit.
- Confirm no credentials or private data are staged.
- Use a clear commit message.

Example:

```powershell
git status --short
git add -- .\docs\08-best-practices.md
git diff --cached
git commit -m "docs: expand Git best practices"
```

Commit-message examples:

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

Never put passwords, tokens, private keys, or other real secrets in
documentation examples.

If a secret is committed, deleting the visible line is not enough because it
remains in Git history. Revoke or rotate it immediately.
