# Learn with GitHub Copilot

GitHub Copilot can act as a learning assistant while you practice Git and
GitHub. It can explain commands, interpret output, compare alternatives, draft
documentation, and help you investigate errors.

Copilot does not replace Git knowledge, testing, code review, or security
controls. You remain responsible for every command you run and every change you
publish.

## Good Learning Uses

Use Copilot to:

- Explain a command before running it
- Explain terminal output line by line
- Compare similar commands
- Translate PowerShell commands into Bash or Command Prompt
- Suggest a safe diagnostic sequence
- Draft Markdown documentation
- Summarize staged changes
- Suggest a commit message
- Explain a merge conflict
- Identify which official documentation to review

## Prompt Pattern

A useful prompt includes:

1. **Context** - operating system, shell, repository state, and goal
2. **Question** - what you need explained or produced
3. **Constraints** - avoid destructive commands, do not expose secrets
4. **Format** - steps, table, command examples, or explanation

Example:

```text
I am a Git beginner using PowerShell on Windows.
My repository is on branch main and git status shows one untracked file.
Explain how to stage only that file, review it, commit it, and push it.
Do not use destructive commands. Explain every command before showing it.
```

## Prompts for Learning Git

### Explain Status

```text
Explain this git status output line by line. Tell me which files are tracked,
untracked, staged, or modified. Do not suggest changes yet.
```

### Compare Commands

```text
Explain the difference between git fetch, git pull, and git pull --ff-only.
Include a safe beginner recommendation.
```

### Review Before Running

```text
Explain exactly what this command does, what it can delete or change, and how
to preview its result safely:

git clean -fd
```

### Translate Shell Syntax

```text
Translate this PowerShell command into Bash and Windows Command Prompt.
Explain any behavior differences:

New-Item -ItemType File -Path "lesson.md"
```

### Suggest a Commit Message

First stage and review the intended changes:

```powershell
git add -- <selected-path>
git diff --cached
```

Then ask:

```text
Review this staged diff and suggest three concise commit messages. Do not
change any files.
```

### Investigate an Error

```text
I ran git push and received the following error. Explain the likely causes,
then give me read-only diagnostic commands before suggesting a fix.
```

## Safe Copilot Workflow

```text
Ask -> Understand -> Inspect -> Run -> Validate
```

1. Ask Copilot for an explanation.
2. Read and understand the proposed command.
3. Inspect the repository with `git status` and `git diff`.
4. Run only the command you understand.
5. Validate the result before continuing.

## Destructive Commands

Treat commands such as these with extra caution:

```text
git reset --hard
git clean -fd
git push --force
git rebase
Remove-Item -Recurse -Force
```

Before using one, ask Copilot to explain:

- What data could be lost
- Whether the action changes local or remote history
- How to preview the effect
- Whether a safer alternative exists
- How to create a backup or recovery point

Do not run a destructive command only because an AI assistant suggested it.

## Protect Sensitive Information

Never include these in a Copilot prompt:

- Passwords
- Personal access tokens
- Private keys
- Cloud credentials
- Customer data
- Confidential source code
- Connection strings
- Internal incident information

Follow your organization's data-classification, privacy, and acceptable-use
policies.

When sharing terminal output, remove:

- Usernames when sensitive
- Email addresses
- Repository URLs for private projects
- Tenant and subscription IDs
- Access tokens
- Internal hostnames and IP addresses

## Verify Copilot Suggestions

Copilot can produce incomplete, outdated, or incorrect suggestions.

Validate against:

- `git help <command>`
- [Git documentation](https://git-scm.com/doc)
- [GitHub Copilot product page](https://github.com/features/copilot)
- [GitHub Copilot documentation](https://docs.github.com/copilot)
- Repository contribution and security policies
- A test repository when practicing risky operations

## Copilot in an Organization

GitHub Copilot can help organizations:

- Accelerate developer onboarding
- Explain unfamiliar code and commands
- Reduce time spent searching documentation
- Draft tests and documentation
- Support consistent development workflows
- Help developers navigate large repositories

It works best alongside:

- Pull-request review
- Branch protection
- Repository governance
- Secret scanning
- Security policies
- Automated tests
- Human accountability

## Practice Exercise

1. Run:

   ```powershell
   git status --short --branch
   ```

2. Ask Copilot to explain every symbol and line.
3. Verify the explanation using `git status`.
4. Make a small documentation change.
5. Ask Copilot which commands are read-only and which modify repository state.
6. Review the change yourself with:

   ```powershell
   git diff
   ```

7. Ask Copilot to suggest a commit message only after staging and reviewing the
   intended file.

## Official References

- [GitHub Copilot documentation](https://docs.github.com/copilot)
- [Responsible use of GitHub Copilot](https://docs.github.com/copilot/responsible-use)
- [GitHub CLI manual](https://cli.github.com/manual/)
