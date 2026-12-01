# Default Branch Policy

## Rule

Every project has `main` as its default branch.

A project may do without `develop`: its branches then start from `main` and its merge requests go to `main`.

## Rationale

Packages and templates are always in a releasable state - `main` is the stable branch, the latest published version.
CI publishes to Packagist/NPM automatically on tag, which is always cut from `main`.

## Enforcement

Configured per-project in GitLab under **Settings > Repository > Default branch**.

Branch protection rules, on every project except the profile repositories (`gitlab-profile`), where the maintainers push to `main` directly:

| Branch | Merge | Push | Force push |
| --- | --- | --- | --- |
| `main` | Maintainers only | No one | No |
| `develop` (the projects that have one) | Maintainers only | No one | No |
| `release/*` | Maintainers only | Maintainers only | No |

Feature/fix branches (`feature/*`, `fix/*`, `hotfix/*`, `wip/*`) are unprotected and auto-deleted after merge.
