# Procyon Studio - Organization Configuration

This repository contains organization-wide configurations for GitHub features.

## Create Issue Branch

The `.github/issue-branch.yml` file configures the [Create Issue Branch](https://github.com/apps/create-issue-branch) app for all repositories in this organization.

### Usage

Comment `/cib` on any issue to create a branch. The branch name follows this pattern:

| Issue Type | Branch Pattern | Example |
|------------|----------------|---------|
| Bug | `bugfix/<issue#>-<title>` | `bugfix/42-login-crash` |
| Enhancement | `enhance/<issue#>-<title>` | `enhance/43-perf-boost` |
| Feature | `feature/<issue#>-<title>` | `feature/44-dark-mode` |
| Documentation | `docs/<issue#>-<title>` | `docs/45-api-docs` |
| Other | `feature/<issue#>-<title>` | `feature/46-misc` |

### Features

- **Draft PR**: Automatically opens a draft PR when branch is created
- **Auto-link**: PR is automatically linked to the issue
- **Auto-close**: Issue is closed when PR is merged
- **Comment**: Bot comments on issue with branch details

### Installation

The app must be installed at: https://github.com/apps/create-issue-branch
