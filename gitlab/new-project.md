# New Project

> **[Handbook][handbook]** › **[GitLab Configuration][gitlab]** › New Project

The method to create a repository and secure it, step by step. Follow the steps in this order: the project stays empty and protected until the first release, and nothing is published before step 12. Each step says what to set, the expected value and how to check it. The detail of every setting is in [Project Settings][project].

---

## Before you start

- You are a **Maintainer** of the subgroup (only a maintainer creates projects) and your account has two-factor authentication, which the group enforces.
- A signing key is set in your GitLab profile and in git: commits and tags are signed (see [Git Rules][git-rules]).
- You know the type of the project, its name (kebab-case) and whether it must be public. A project that must not be seen (an application, a server setup) is private.

| What | Subgroup | Start from |
| :--- | :--- | :--- |
| A Composer package `zairakai/*` | `php-packages` | the template `php-package` |
| An npm package `@zairakai/*` | `npm-packages` | the template `npm-package` |
| A Docker image | `dockers` | no template |
| A Laravel application | a group of its own | the template `laravel-13` (or `laravel-12`) |
| Courses and tutorials | `learning` | no template |

A kind of project that has no subgroup yet needs one first: see [New Group][new-group].

---

## Step 1: create the empty project

Create the project in the subgroup, **empty**: no README, no `.gitignore`, no license (the template brings them). Do not set anything else yet.

The project inherits from its groups, without any action: two-factor authentication, the ban on sharing the project with other groups, the labels, the CI variables, the runners (instance runners are disabled), and the initial protection of `main`.

---

## Step 2: features

Set the features of its type in **Settings > General > Visibility, project features, permissions**:

| Feature | Composer and npm packages | Docker images | Templates |
| :--- | :--- | :--- | :--- |
| Issues, merge requests, CI/CD, releases | enabled | enabled | issues, CI/CD and releases disabled |
| Package registry | enabled | disabled | disabled |
| Container registry | disabled | enabled | disabled |
| Pages | enabled (the documentation site) | disabled | disabled |
| Service Desk | enabled | enabled | enabled |

Everywhere: forks, wiki, snippets, Git LFS, model registry, monitor, environments, feature flags and infrastructure are **disabled**; Security and compliance is for project members only.

---

## Step 3: first push

1. Copy the template, run `bash scripts/init.sh` and push the result to `main` (see [Start a project from a template][tools]). The first push is allowed because the initial protection of the group lets the maintainers push to `main`.
2. For a package or an image, create `develop` from `main`.

From the next step on, nobody pushes to `main` again.

---

## Step 4: protect the branches

In **Settings > Repository > Branch rules**:

| Branch | Allowed to merge | Allowed to push | Force push |
| :--- | :--- | :--- | :--- |
| `main` | Maintainers | No one | No |
| `develop` | Maintainers | No one | No |
| `release/*` | Maintainers | Maintainers | No |

The default branch is `main` (see [Default Branch Policy][default-branch]). Check it:

```bash
glab api projects/zairakai%2Fphp-packages%2Fmy-package/protected_branches
```

Every rule must show `"allow_force_push": false`, with the access levels above (`0` is no one, `40` is maintainers).

---

## Step 5: protect the tags

In **Settings > Repository > Protected tags**:

| Tag | Allowed to create |
| :--- | :--- |
| `*` | No one |
| `*.*.*` | Maintainers |

Only a maintainer can create a version tag. Check it with `glab api projects/<path>/protected_tags`.

---

## Step 6: merge requests

In **Settings > Merge requests**:

- merge method: **merge commit** (no semi-linear history, no fast-forward);
- squash: **not allowed** (a developer squashes on their machine, before the request, if it helps);
- **Pipelines must succeed** and **All threads must be resolved**; skipped pipelines are not considered successful;
- the source branch is deleted after the merge;
- the merge commit and suggestion templates of [Project Settings][project].

---

## Step 7: CI/CD

In **Settings > CI/CD**:

- the file is `.gitlab-ci.yml`, and it only `include:`s the shared pipeline of the dev tools with a `ref:` pinned to a tag;
- Auto DevOps is off, the pipeline is cancelled when a newer one starts, shallow clone `20`, timeout `1h`;
- the minimum role to use pipeline variables is Developer, and manually defined variables are **not displayed**;
- the job token cannot push to the repository.

**A project has no variable.** They are set on the groups and inherited (see [Group Settings][group] and [Subgroup Settings][subgroup]). The secrets are protected: only a protected branch or tag can read them, which is why a release is made from `main` with a tag.

The first pipeline must be green. The shared pipeline of the packages runs the **secret detection** and the **security audit** of the dependencies, and the pipeline of an image runs the secret detection and a vulnerability scan (Trivy): a failure there is a finding to fix, not to skip.

---

## Step 8: security files

- `SECURITY.md`, `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` come from the template or from `--publish=governance` of the dev tools. They refer to the global policy of this handbook.
- `SECURITY.md` carries the address of the **Service Desk** of the project (**Settings > General > Service Desk**): reports of a vulnerability arrive there, as confidential tickets.

---

## Step 9: labels and board

A project **creates no label**: it uses those of the main group and of its subgroup (see [Labels][labels]). If a label is missing, create it in the group first.

One thing is set in each project: prioritize the four `Priority::` labels in **Manage > Labels** (the star), in this order: `Critical`, `High`, `Medium`, `Low`. GitLab does not let a group do it for its projects. The board follows [Work Items][work-items].

---

## Step 10: your computer

1. Clone the project and install the dependencies: the dev tools publish their files at the install.
2. Enable the git hooks: `make install-hooks`. They check the commit message, the quality before the commit and the quality gate before the push.
3. Run `make setup-check` (the files of the setup that are missing or that differ) and `make quality`.

---

## Step 11: verify

| Check | Expected |
| :--- | :--- |
| Direct push to `main` | refused |
| A tag created by a non-maintainer | refused |
| A merge request with a failing pipeline | cannot be merged |
| A secret committed by mistake | caught by the secret detection |
| `SECURITY.md` | has the Service Desk address of this project |
| The variables of the project | none |

If one check fails, fix the setting of its step before going on.

---

## Step 12: first release

A maintainer creates the tag `X.Y.Z` from `main` (see [Versioning][versioning]). The pipeline publishes, and nothing else does:

- **Composer package**: submit the package once on packagist.org; the pipeline then notifies Packagist.
- **npm package**: npm must trust the project and the publication job (the trusted publisher of the package on npmjs.com). The pipeline publishes with an OIDC token: no npm token is created or stored.
- **Docker image**: the pipeline of the image.

A package also gets its documentation site and its automatic updates from the dev tools: see [Tools and templates][tools] and [Dependency Management][dependency-management].

---

## Never

- Never put a secret in the repository, in a pipeline file or in a variable of the project.
- Never create a personal token for the project, and revoke any token that was only needed for the setup (see [Secrets and Tokens][secrets]).
- Never push to `main`, never force push, never fork.
- Never tag without a green pipeline on `main`.

---

**[Back to GitLab Configuration][gitlab]**

[handbook]: ../README.md
[gitlab]: ./README.md
[project]: ./project.md
[group]: ./group.md
[subgroup]: ./subgroup.md
[labels]: ./labels.md
[work-items]: ./work-items.md
[new-group]: ./new-group.md
[secrets]: ../policies/secrets.md
[tools]: ../tools/README.md
[git-rules]: ../policies/git-rules.md
[versioning]: ../policies/versioning.md
[default-branch]: ../docs/default-branch-policy.md
[dependency-management]: ../policies/dependency-management.md
