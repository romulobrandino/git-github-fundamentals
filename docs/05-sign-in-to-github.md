# Sign In to GitHub

GitHub account passwords are not used for Git operations over HTTPS.

For beginners, use GitHub CLI with browser authentication.

## Sign In

```powershell
gh auth login --web --git-protocol https
```

Follow the browser prompts.

## Verify Authentication

```powershell
gh auth status
```

This displays:

- The authenticated account
- The GitHub host
- The Git protocol
- Token scopes
- Whether authentication is valid

## Configure Git to Use GitHub CLI

```powershell
gh auth setup-git
```

This configures Git credential handling for authenticated GitHub hosts.

## Other Authentication Methods

### Git Credential Manager

Git for Windows normally includes Git Credential Manager. It stores credentials
in Windows Credential Manager and supports browser authentication and MFA.

### SSH

SSH keys are a strong alternative but require key generation and registration
with GitHub.

### Personal Access Token

Use a fine-grained personal access token only when required. Never place a
token in:

- A repository
- A script
- A command shown in documentation
- A remote URL
- A screenshot

## Open the Current Repository

```powershell
gh repo view --web
```
