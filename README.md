# git-secrets-history

> Deleting the key from HEAD does not delete it from the repo.

**Status:** 🚧 In development

## Overview

Search the full git history, not just the working tree, for secret patterns with an allowlist for test fixtures, and print the commit that introduced each one.

## Features

- Walks every reachable commit and blob, including branches, tags and dangling objects
- Reports the introducing commit, author and date for each finding, not just the file path
- Marks whether a secret is still live at HEAD or only survives in history
- Allowlist by path glob, entropy threshold and rule ID so test fixtures and example keys stay quiet
- Ships default rules for AWS keys, GitHub and Slack tokens, private key blocks, plus custom regex rules
- Incremental scan from a stored marker commit, for a pre-push hook or a CI job that must stay fast

## Stack

Go + `go-git` for object traversal, `cobra` for the CLI, `hashicorp/go-multierror` for aggregated results; rule format is compatible with gitleaks TOML.

## Usage

```bash
git-secrets-history scan --repo . --since-commit HEAD~500 --allowlist .secretsignore --format sarif
```

## License

MIT

---

Archived on 2026-11-05. The idea moved to [secrets-precommit](https://github.com/moveeeax/secrets-precommit/issues/1).
