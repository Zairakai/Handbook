# Glossary

> **[Handbook][handbook]** › **[Decisions & Quick References][docs]** › Glossary

The words of this handbook, in alphabetical order.

| Term | Meaning |
| :--- | :--- |
| **Area** | A label (`Area::`) that says which part of the project a ticket touches (see [Labels][labels]). |
| **Cascade** | The chain of updates: once a package has a new version on its registry, the projects that use it are updated, then theirs (see [Dependency Management][dependency-management]). |
| **Cooldown** | The delay (3 days by default) that a new version waits before an automatic update takes it, so that a faulty release can be pulled first. |
| **Dev tools** | The shared packages that publish the configuration, the hooks and the checks to every project (see [Tools and templates][tools]). |
| **Group, subgroup** | The levels of GitLab that hold the projects and their shared settings (see [Group Settings][group]). |
| **Hotfix** | A fix that starts from `main` to correct a published version (see [Incidents][incidents]). |
| **Kind** | A label (`Kind::`) that gives the type of work: feature, bug, security, and the others (see [Labels][labels]). |
| **Maintainer** | The role that merges, tags and releases. A developer proposes a change and does not merge it. |
| **Merge request (MR)** | The request to merge a branch into another. A pull request is the same thing on GitHub (see [Pull Requests][pull-requests]). |
| **Pinned** | Fixed to an exact version or tag (`ref:` of the shared pipeline, an `ARG` of a Dockerfile) so that a build gives the same result. |
| **Pre-release** | A version with a suffix (`1.2.0-rc.1`), published under the npm tag `next`. |
| **Protected branch or tag** | One that GitLab guards: who may push, merge or create it is restricted (see [Default Branch Policy][default-branch]). |
| **Service Desk** | The e-mail address of a project that turns a message into a confidential ticket (see [Security][security]). |
| **Shared pipeline** | The CI definition that every project includes with a pinned `ref:` (see [CI Pipelines][ci-pipelines]). |
| **Tracking issue** | An issue that stands for an epic when the plan has no epics (see [Work Items][work-items]). |
| **Trusted publishing** | The way to publish to npm without a token: npm trusts the project and the job, and authenticates it by OIDC (see [Secrets and Tokens][secrets]). |
| **Work item** | An epic, an issue or a task, the units of planning in GitLab (see [Work Items][work-items]). |

---

**[Back to Decisions & Quick References][docs]**

[handbook]: ../README.md
[docs]: ./README.md
[labels]: ../gitlab/labels.md
[dependency-management]: ../policies/dependency-management.md
[tools]: ../tools/README.md
[group]: ../gitlab/group.md
[incidents]: ../policies/incidents.md
[pull-requests]: ../policies/pull-requests.md
[default-branch]: ./default-branch-policy.md
[security]: ../SECURITY.md
[ci-pipelines]: ../policies/ci-pipelines.md
[work-items]: ../gitlab/work-items.md
[secrets]: ../policies/secrets.md
