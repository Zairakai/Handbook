<p align="center">
  <img src="https://gitlab.com/zairakai/handbook/-/raw/main/assets/banner.png" alt="Zairakai Handbook: the central source of truth for Zairakai engineering standards" width="720">
</p>

# Zairakai Handbook

Welcome to the central source of truth for **Zairakai Engineering Standards**.  
This repository defines the unified rules, workflows, and policies applied across all projects in the ecosystem: _PHP packages, NPM packages, Laravel applications, Vue.js frontends, Bash scripts, and more._

---

## Contents

| Section | What it holds |
| :--- | :--- |
| **[Policies][policies]** | Git rules, pull requests, CI pipelines, versioning, dependency management. |
| **[Coding Standards][standards]** | Bash, EditorConfig, JavaScript / Vue.js, Makefile, PHP, Laravel, SCSS / CSS / Blade, testing. |
| **[GitLab Configuration][gitlab]** | Group, subgroup and project settings, labels, work items, and the steps to set up a new project. |
| **[Tools and templates][tools]** | Where the dev tools and the templates are, and how to start a project from a template. |
| **[Decisions and quick references][docs]** | Getting started on a project, and standalone decision records such as the default branch policy. |

The community files are [Contributing][contributing], [Security][security] and [Code of Conduct][code-of-conduct].

## How to Use This Handbook

Reference this handbook from the Markdown files of your project instead of duplicating content:

```markdown
> This project follows the [Zairakai Global Security Policy][handbook-security].

[handbook-security]: https://gitlab.com/zairakai/handbook/-/blob/main/SECURITY.md
```

The `dev-tools` packages publish the governance files to your project:

```bash
# PHP project
bash vendor/zairakai/laravel-dev-tools/scripts/setup-package.sh --publish=governance

# NPM project
bash node_modules/@zairakai/js-dev-tools/scripts/setup-project.sh --publish=governance
```

Every Merge Request follows the rules defined here. Any deviation is flagged by the quality gate (`make quality` and the pipeline).

---

**Unified and Centralized by [Zairakai][zairakai]**

[gitlab]: ./gitlab/README.md
[tools]: ./tools/README.md
[contributing]: ./CONTRIBUTING.md
[security]: ./SECURITY.md
[code-of-conduct]: ./CODE_OF_CONDUCT.md
[policies]: ./policies/README.md
[standards]: ./standards/README.md
[docs]: ./docs/README.md
[zairakai]: https://gitlab.com/zairakai
