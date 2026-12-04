# Contributing

Thank you for helping improve this beginner guide.

## Ways to Contribute

- Correct an error
- Clarify a confusing explanation
- Add a safe beginner example
- Improve accessibility
- Report a broken link
- Suggest a common Git problem

## Before You Begin

1. Search existing issues.
2. Do not include credentials, tokens, private keys, or customer data.
3. Keep examples beginner-friendly.
4. Prefer official Git and GitHub documentation as references.

## Contribution Workflow

1. Fork or clone the repository.
2. Create a descriptive branch:

   ```powershell
   git switch -c docs/improve-staging-explanation
   ```

3. Make one focused change.
4. Review it:

   ```powershell
   git status --short
   git diff
   ```

5. Stage selected paths:

   ```powershell
   git add -- <path>
   ```

6. Review the staged snapshot:

   ```powershell
   git diff --cached
   ```

7. Commit:

   ```powershell
   git commit -m "docs: improve staging explanation"
   ```

8. Push the branch:

   ```powershell
   git push --set-upstream origin docs/improve-staging-explanation
   ```

9. Create a pull request:

   ```powershell
   gh pr create --fill
   ```

## Writing Style

- Use plain language.
- Explain commands before combining them.
- Include expected results when helpful.
- Warn before destructive commands.
- Use PowerShell for primary examples.
- Add Bash or Command Prompt equivalents only when they improve understanding.
- Keep lines reasonably short for readable diffs.

## Commit Messages

Examples:

```text
docs: explain Git commit identity
fix: correct GitHub authentication command
chore: update contribution template
```
