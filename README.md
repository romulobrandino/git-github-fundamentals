# Git and GitHub Fundamentals

A beginner-friendly introduction to Git and GitHub using Windows and PowerShell.

This guide focuses on the first practical workflow:

```text
Install -> Configure identity -> Sign in -> Clone
        -> Review changes -> Stage -> Commit -> Push
```

## What You Will Learn

- What Git is and how it differs from GitHub
- How to install Git, GitHub CLI, and Visual Studio Code
- The difference between commit identity and GitHub authentication
- How to sign in securely without placing credentials in files
- How to create or clone a repository
- How to review, stage, commit, and publish selected changes
- How to keep a local repository synchronized with GitHub
- How to avoid common and potentially destructive mistakes

## Lessons

1. [What Is Git?](docs/01-what-is-git.md)
2. [What Is GitHub?](docs/02-what-is-github.md)
3. [Installation](docs/03-installation.md)
4. [Git Identity vs. GitHub Authentication](docs/04-identity-vs-authentication.md)
5. [Sign In to GitHub](docs/05-sign-in-to-github.md)
6. [Create, Clone, Commit, and Push](docs/06-first-repository.md)
7. [Daily Git Workflow](docs/07-daily-workflow.md)
8. [Best Practices](docs/08-best-practices.md)
9. [Common Problems](docs/09-common-problems.md)
10. [Glossary](docs/10-glossary.md)
11. [Cheat Sheet](docs/cheat-sheet.md)

The [documentation index](docs/README.md) provides another way to navigate the
guide.

## Prerequisites

- A computer running Windows, macOS, or Linux
- A [GitHub account](https://github.com/signup)
- A terminal
- No previous Git experience required

Examples use PowerShell unless otherwise stated.

## Important Security Rule

Never commit passwords, personal access tokens, private keys, connection
strings, or other secrets. GitHub account passwords are not used for Git
operations over HTTPS.

## Official References

- [Git documentation](https://git-scm.com/doc)
- [GitHub Git guide](https://docs.github.com/get-started/using-git/about-git)
- [GitHub CLI documentation](https://cli.github.com/manual/)

## Contributing and Support

- [Contributing guidelines](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Security policy](SECURITY.md)
