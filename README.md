<p align="center">
  <img src="https://gitlab.com/zairakai/handbook/-/raw/main/assets/banner.png" alt="Zairakai Handbook: the central source of truth for Zairakai engineering standards" width="720">
</p>

# Zairakai Handbook

Welcome to the central source of truth for **Zairakai Engineering Standards**.  
This repository defines the unified rules, workflows, and policies applied across all projects in the ecosystem: _PHP packages, NPM packages, Laravel applications, Vue.js frontends, Bash scripts, and more._

---

## Core Documents

| Document | Purpose |
| :--- | :--- |
| **[Contributing][contributing]** | Standard workflow for contributing to any Zairakai project. |
| **[Security][security]** | Vulnerability reporting channels and response timelines. |
| **[Code of Conduct][code-of-conduct]** | Expected behavior and community standards. |

---

## GitLab Configuration

Group and project settings - see **[GitLab Configuration][gitlab]** for the overview.

| Page | Description |
| :--- | :--- |
| **[Group Settings][gitlab-group]** | Permissions, 2FA, branch protection defaults, package registry |
| **[Project Settings][gitlab-project]** | Visibility, branch rules, merge method, CI/CD, commit templates |

---

## Policies

Rules and processes - see **[Policies][policies]** for the overview.

| Policy | Description |
| :--- | :--- |
| **[Git Rules][git-rules]** | Commit format, branching strategy, breaking changes, and ticket requirements. |
| **[Pull Requests][pull-requests]** | Request title and description, merge order, checks. |
| **[CI Pipelines][ci-pipelines]** | Quality gate, segmentation, images, versions from tags, secrets. |
| **[Versioning][versioning]** | SemVer, release process, git tags, Packagist/NPM publishing. |
| **[Dependency Management][dependency-management]** | How to update PHP and JS dependencies safely. |

---

## Packages

Centralized dev toolchain packages - see **[Packages][packages-overview]** for the overview.

| Package | Type | Description |
| :--- | :--- | :--- |
| **[zairakai/laravel-dev-tools][laravel-dev-tools]** | Composer | PHP/Laravel: PHPStan, Pint, Rector, PHPInsights, BATS, Makefile, git hooks, GitLab CI |
| **[@zairakai/js-dev-tools][js-dev-tools]** | npm | JS/TS: ESLint, Prettier, Stylelint, Vitest, Knip, TypeScript, Makefile, git hooks |

Both extend a base package (`stanislas-poisson/php-dev-tools`, `@stanislas-poisson/js-dev-tools`), see the [overview][packages-overview].

---

## Templates

Production-ready boilerplates - see **[Templates][templates]** for the overview.

| Template | Stack | Description |
| :--- | :--- | :--- |
| **[Laravel 12][laravel-12-template]** | Laravel 12 + Vue 3 + TypeScript | Full-stack boilerplate - API, Blade, frontend, auth, i18n, seeders, Vitest, BATS. |
| **Laravel 13** | Laravel 13 + Vue 3 + TypeScript | Same as Laravel 12 boilerplate, targeting `laravel/framework: ^13.0`. |
| **[npm-package][npm-package-template]** | TypeScript - ESM + CJS | Boilerplate for `@zairakai/*` NPM packages. |
| **[php-package][php-package-template]** | PHP 8.4 - Laravel 12\|13 | Boilerplate for `zairakai/*` Composer packages. |

---

## Coding Standards

Full standards by language and tool - see **[Coding Standards][standards]** for the overview.

| Standard | Description |
| :--- | :--- |
| **[Bash][bash]** | Shebang, variables, control structures, ShellCheck. |
| **[EditorConfig][editorconfig]** | Indentation, line endings, charset - cross-editor consistency. |
| **[JavaScript / Vue.js][javascript-vue]** | Components, Pinia stores, ESLint, Prettier, Vite. |
| **[Makefile][makefile]** | Syntax, phony targets, unified Make system. |
| **[PHP][php]** | PSR-12, strict types, naming, PHPStan, Rector, PHPInsights. |
| **[Laravel][laravel]** | Controllers, Form Requests, Eloquent, routes, Service Providers. |
| **[SCSS / CSS / Blade][scss-css-blade]** | BEM, Prettier, Stylelint, Blade conventions. |
| **[Testing][testing]** | PHPUnit, Vitest, BATS - coverage 75% minimum, 90% target, structure, naming. |

---

## Decisions & Quick References

Standalone decision records - see **[Decisions][docs]** for the index.

| Document | Description |
| :--- | :--- |
| **[Default Branch Policy][default-branch]** | Default branch per project type and rationale |

---

## How to Use This Handbook

### For Project Maintainers

Reference this handbook from your project's local Markdown files instead of duplicating content:

```markdown
> This project follows the [Zairakai Global Security Policy][handbook-security].

[handbook-security]: https://gitlab.com/zairakai/handbook/-/blob/main/SECURITY.md
```

Use the `dev-tools` packages to publish pre-configured stub files to your project:

```bash
# PHP project
bash vendor/zairakai/laravel-dev-tools/scripts/setup-package.sh --publish=governance

# NPM project
bash node_modules/@zairakai/js-dev-tools/scripts/setup-project.sh --publish=governance
```

### For Contributors

Follow the rules defined here for every Merge Request. Any deviation is flagged by the automated quality gates (`make quality` / CI pipeline).

---

**Unified and Centralized by [Zairakai][zairakai]**

[gitlab]: ./gitlab/README.md
[gitlab-group]: ./gitlab/group-settings.md
[gitlab-project]: ./gitlab/project-settings.md
[packages-overview]: ./packages/README.md
[laravel-dev-tools]: ./packages/laravel-dev-tools/README.md
[js-dev-tools]: ./packages/js-dev-tools/README.md
[templates]: ./templates/README.md
[laravel-12-template]: ./templates/laravel-12/README.md
[npm-package-template]: ./templates/npm-package/README.md
[php-package-template]: ./templates/php-package/README.md
[contributing]: ./CONTRIBUTING.md
[security]: ./SECURITY.md
[code-of-conduct]: ./CODE_OF_CONDUCT.md
[policies]: ./policies/README.md
[git-rules]: ./policies/git-rules.md
[pull-requests]: ./policies/pull-requests.md
[ci-pipelines]: ./policies/ci-pipelines.md
[versioning]: ./policies/versioning.md
[dependency-management]: ./policies/dependency-management.md
[standards]: ./standards/README.md
[bash]: ./standards/bash.md
[editorconfig]: ./standards/editorconfig.md
[javascript-vue]: ./standards/javascript-vue.md
[makefile]: ./standards/makefile.md
[php]: ./standards/php.md
[laravel]: ./standards/laravel.md
[scss-css-blade]: ./standards/scss-css-blade.md
[testing]: ./standards/testing.md
[docs]: ./docs/README.md
[default-branch]: ./docs/default-branch-policy.md
[zairakai]: https://gitlab.com/zairakai
