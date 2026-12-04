# Security Policy

## Supported Content

The latest version on the default branch is the supported version of this
documentation.

## Reporting a Security Concern

Do not open a public issue for:

- Exposed credentials
- Personal access tokens
- Private keys
- Sensitive personal information
- Instructions that could cause data loss
- A vulnerability in repository automation

Use GitHub's private security-advisory feature when available, or contact the
repository owner privately through their GitHub profile.

## If You Commit a Secret

1. Revoke or rotate the secret immediately.
2. Do not assume deleting the visible line removes it from Git history.
3. Stop using the affected credential.
4. Notify the appropriate repository or security owner.
5. Follow the organization's approved history-cleanup process.

## Safe Examples

Documentation must use placeholders:

```text
YOUR_USERNAME
YOUR_EMAIL
YOUR_TOKEN
OWNER/REPOSITORY
```

Never use real credentials in examples, screenshots, command history, issues,
or pull requests.
