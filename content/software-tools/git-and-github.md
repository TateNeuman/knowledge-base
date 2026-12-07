---
title: Git and GitHub
date: '2026-12-07'
description: Track changes, collaborate, and publish projects with version control.
---

*Category: [[software-tools/index|Software Tools]]*

Git is a version control system that records changes to files. It allows developers to review what changed, compare versions, and work on separate lines of development. GitHub is a hosting and collaboration platform for Git repositories. Git can work locally even when a developer is not connected to GitHub.

## Essential terms

| Term | Meaning |
|---|---|
| Repository | Project files and their version history |
| Commit | Recorded snapshot of staged changes |
| Branch | Named line of development |
| Remote | Another copy of the repository |
| Pull request | Proposal to review and merge changes |

A commit message should explain the purpose of a change. Small, focused commits are easier to review than one commit containing multiple unrelated tasks.

## Practical workflow

```bash
git status
git add content/programming/index.md
git commit -m "feat: update programming navigation"
git push
```

These commands inspect changes, stage a specific file, create a commit, and send it to the configured remote branch. In GitHub Desktop, the same workflow can be completed by selecting the file, writing a summary, committing, and pushing.

## Collaboration and safeguards

Before pushing, inspect the diff and confirm the intended files are included. Avoid committing credentials, private records, or unnecessary generated files. When developing a feature with a team, a separate branch and pull request make review easier. If a conflict occurs, read both versions before choosing which changes to retain.

A repository README should explain the project's purpose, setup steps, and usage. This makes a repository valuable for [[career-development/building-a-technical-portfolio|Building a Technical Portfolio]] and supports the [[software-tools/software-development-life-cycle|Software Development Life Cycle]] by recording the history of decisions and changes.

## Related Topics

- [[software-tools/visual-studio-code|Visual Studio Code]]
- [[cybersecurity/authentication-password-security|Authentication and Password Security]]

## Sources

- [GitHub. Get Started with GitHub](https://docs.github.com/en/get-started)
- [GitHub. About the Repository README File](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)

See the [[references|References]] page for the full source index.
