# Contributing to Halimi Research

Thank you for your interest in contributing. This file is the default contribution guide for Halimi Research repositories; a repository-specific `CONTRIBUTING.md` takes precedence where one exists.

## Workflow

1. Fork the repository, or create a branch if you are a member.
2. Use descriptive branch names: `feat/<name>`, `fix/<name>`, `docs/<name>`, `chore/<name>`.
3. Keep changes focused: one pull request, one purpose.
4. Run the repository's tests and linters before opening a pull request.
5. Open a pull request against the default branch and fill in the template.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org/):

```text
feat: add alert correlation rule
fix: handle empty session token
docs: clarify setup steps
```

## Code review

- At least one approving review is required before merging.
- Address or resolve every review conversation.
- Squash merging is preferred to keep history linear.

## Security

Never commit secrets, tokens, or private keys. Report vulnerabilities privately as described in [SECURITY.md](SECURITY.md), not in public issues.
