# Global Contributing Guide

> **[Handbook][handbook]** › Contributing

We welcome contributions to any Zairakai project!  
This document defines the standard workflow and expectations for all contributors.

---

## Standard Workflow

Every contribution follows these 7 steps to ensure consistency and quality.

| Step | Action | Description |
| :--- | :--- | :--- |
| **1. Discuss** | Open Issue | Always discuss your intent in an issue before starting work. |
| **2. Setup** | Local Env | Follow the local `README.md` to install dependencies and git hooks. |
| **3. Branch** | `feature/#TICKET-name` | Create a branch from `develop` (`hotfix/` from `main`) following the [naming convention][git-rules]. |
| **4. Implement** | Code | Follow the project's specific style and architecture. |
| **5. Quality** | `make quality` | All projects use the **Unified Make System** for quality enforcement. |
| **6. Commit** | [Git Rules][git-rules] | Use Conventional Commits with a mandatory ticket number. |
| **7. MR** | Merge Request | Open a Merge Request to `develop` once all checks pass. A release brings `develop` into `main` ([Pull Requests][pull-requests]). |

A repository without a `develop` branch, such as this handbook, takes its branches from `main` and opens its Merge Requests to `main`.

---

## Types of Contributions

| Type | Expectation |
| :--- | :--- |
| **Bug Reports** | Use templates. Provide reproduction steps and environment details. |
| **Features** | Must solve a clear problem. Architecture must remain modular. |
| **Documentation** | Markdown must be linted via `make markdownlint`. |
| **Tooling** | Any change to `Makefile` or `scripts/` must be ShellCheck compliant. |

---

## Quality First

At Zairakai, we don't compromise on quality:

- **No breaking changes** without major version bump.
- **No merge** without green quality gate (`make quality`).
- **No commit** without ticket reference.
- **No squash in a merge request**: merge commits only, so that the history of each branch stays readable. Squashing your own commits on your machine, before the request, is your call.
- **No tag** from a contributor: version tags are reserved for maintainers ([Versioning][versioning]).

---

**[Back to Handbook][handbook]**

[handbook]: ./README.md
[git-rules]: ./policies/git-rules.md
[pull-requests]: ./policies/pull-requests.md
[versioning]: ./policies/versioning.md
