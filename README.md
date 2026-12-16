# Spotme/.github

Shared GitHub configuration for the Spotme org.

**This repo is public.** It must stay public: package repos read the shared
release-drafter config from here with their default workflow token, which
cannot read private repos. Never put secrets, customer names or internal URLs
here.

## Claude code review

`.github/workflows/claude-code-review.yml` is a reusable workflow with two jobs:
`review` posts a Claude code review when a PR is opened, reopened or marked ready;
`risk` adds an advisory `risk-low` / `risk-medium` / `risk-high` label and a
one-line reason, and updates them on every push. It never approves a PR.

To add it to a repo:

1. Give the repo access to the `CLAUDE_CODE_OAUTH_TOKEN` org secret.
2. Add `.github/workflows/claude-code-review.yml`:

```yaml
name: Claude Code Review
on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]
permissions:
  contents: read
  pull-requests: write
  issues: write
  checks: read
  statuses: read
  id-token: write
jobs:
  claude:
    uses: Spotme/.github/.github/workflows/claude-code-review.yml@main
    secrets: inherit
    with:
      risk_notes: |
        - What reaches every customer, can't be reverted, or breaks easily in this repo.
```

The jobs skip themselves on the PR that adds this file, so the first review comes
on the next PR.

## pkg-* release automation

| File | Purpose |
|------|---------|
| `.github/workflows/pkg-release-drafter.yml` | Reusable workflow. On every PR merged into a package repo's default branch: derives the version label from the PR title, excludes revert pairs, freezes the draft on `release:new`, runs release-drafter, deletes empty drafts and rebuilds the `## Requires` section. |
| `.github/workflows/pkg-requires-check.yml` | Reusable workflow. Validates `### Requires` in PR descriptions (`pkg-*` and `backend/<name>` entries). |
| `.github/pkg-release-drafter.yml` | release-drafter config shared by all package repos. A repo only needs its own `.github/pkg-release-drafter.yml` to override it. |
| `.github/PULL_REQUEST_TEMPLATE.md` | Org-wide default PR template with the `### Requires` block. Used by every repo that has no PR template of its own. |

Package repos call the workflows with a short caller file:

```yaml
on:
  pull_request:
    types: [closed]
jobs:
  draft:
    uses: Spotme/.github/.github/workflows/pkg-release-drafter.yml@main
```

Both workflows run only in repos whose name starts with `pkg-`. The drafter
works on whatever the repo's default branch is (`dev`, `main`, ...).

Source and design notes: `pkg-release-automation` (ENGINEER-MANUAL.md, README.md).
