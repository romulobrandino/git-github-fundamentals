# Installation

The Windows examples use Git for Windows, GitHub CLI, PowerShell, and Visual
Studio Code.

## Install on Windows with Winget

```powershell
winget install --id Git.Git
winget install --id GitHub.cli
winget install --id Microsoft.VisualStudioCode
```

Restart the terminal after installation.

## Verify

```powershell
git --version
gh --version
code --version
$PSVersionTable.PSVersion
```

## Recommended Git Defaults

Use `main` for newly initialized repositories:

```powershell
git config --global init.defaultBranch main
```

Display the current global configuration:

```powershell
git config --global --list
```

## Other Operating Systems

- [Install Git](https://git-scm.com/downloads)
- [Install GitHub CLI](https://cli.github.com/)
- [Install Visual Studio Code](https://code.visualstudio.com/download)

Shell commands differ:

| Action | PowerShell | Bash | Command Prompt |
|---|---|---|---|
| Current directory | `Get-Location` or `pwd` | `pwd` | `cd` |
| List files | `Get-ChildItem` or `ls` | `ls` | `dir` |
| Create directory | `mkdir docs` | `mkdir -p docs` | `mkdir docs` |
| Create empty file | `New-Item -ItemType File file.md` | `touch file.md` | `type nul > file.md` |

Be careful with `>` because it replaces existing file content.
