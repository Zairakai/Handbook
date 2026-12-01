# Tools and templates

> **[Handbook][handbook]** › Tools and templates

The dev tools and the templates are projects of their own. Each one documents itself in its repository, with its README and, for the tools, a documentation site generated from the code. This page says where to find them.

---

## Dev tools

One toolkit for each ecosystem: the quality tools, the `make` targets, the git hooks, the GitLab CI templates and the automatic update of the dependencies.

| Tool | Type | Holds | Repository | Documentation |
| :--- | :--- | :--- | :--- | :--- |
| **zairakai/laravel-dev-tools** | Composer | PHPStan, Pint, Rector, PHP Insights, markdownlint, BATS, Makefile, git hooks, GitLab CI | [laravel-dev-tools][laravel-dev-tools] | [Site][laravel-dev-tools-docs] |
| **@zairakai/js-dev-tools** | npm | ESLint, Prettier, Stylelint, Vitest, Knip, TypeScript, markdownlint, Makefile, git hooks, GitLab CI | [js-dev-tools][js-dev-tools] | [Site][js-dev-tools-docs] |

The generic part of each toolkit lives in a package of the personal account, which the zairakai package requires and extends. The paths of the zairakai package do not change.

| Base package | Type | Used by | Repository |
| :--- | :--- | :--- | :--- |
| **stanislas-poisson/php-dev-tools** | Composer | zairakai/laravel-dev-tools | [php-dev-tools][php-dev-tools] |
| **@stanislas-poisson/js-dev-tools** | npm | @zairakai/js-dev-tools | [js-dev-tools (base)][base-js-dev-tools] |

### The base packages on GitHub

The two base packages are repositories on GitHub, with their own workflows:

- **CI**: on every pull request and on every push to `main` and `develop`.
- **Release**: a tag `X.Y.Z` (or `X.Y.Z-prerelease`) on `main` publishes the release. The workflow checks the format of the tag against the variable `VERSION_TAG_REGEX` of the repository, that the tag is on `main` and that the CI passed on the tagged commit, then creates the GitHub release. Packagist reads the tags of the PHP base package by itself. The workflow of the JavaScript base package also checks that `package.json` holds the version of the tag, then publishes to npm with trusted publishing (OIDC and provenance, no token): `latest` for a final version, `next` for a pre-release. Then it starts the update of the group tools that require it.
- **Dependabot** proposes the updates every week, on `develop`, and raises the alerts. What it must skip is a block of `.github/dependabot.yml` between `# BEGIN dependency-policy` and `# END dependency-policy`, which nobody edits by hand.
- **Policy sync**: every day, the workflow rewrites that block from the dependency policy and, when it is out of date, opens a signed pull request set to merge when the CI passes.
- **Policy**: a pull request into `develop` fails when it updates a package that the dependency policy holds back.

The packages that no project updates yet, and why, are listed in [dependency-policy][dependency-policy]. How the updates work is in [Dependency Management][dependency-management].

---

## Templates

Boilerplates to start a new project. Each one keeps only what the dev tools do not publish, and a script turns it into your project.

| Template | Start here for | Repository |
| :--- | :--- | :--- |
| **php-package** | A `zairakai/*` Composer package for Laravel: PHP 8.4, Laravel 12 and 13 | [php-package][php-package] |
| **npm-package** | A `@zairakai/*` npm package in TypeScript | [npm-package][npm-package] |
| **laravel-13** | A full-stack Laravel 13 application with Vue 3 and TypeScript | [laravel-13][laravel-13] |
| **laravel-12** | The same application on Laravel 12 | [laravel-12][laravel-12] |

### Start a project from a template

1. Copy the folder of the template, then run `bash scripts/init.sh`. It asks for the name and the description, replaces the placeholders, installs the dependencies in Docker, publishes the files of the dev tools, formats them and removes itself.
2. Reduce `.gitignore` to what the new repository needs: it lists a lot on purpose. Keep the personal blocks of the [Gitignore standard][gitignore].
3. Replace the banner and the icon, then write the README.
4. Set up the repository on GitLab: [New Project][new-project].

The README of each template says what it asks for and what it publishes.

---

**[Back to Handbook][handbook]**

[handbook]: ../README.md
[laravel-dev-tools]: https://gitlab.com/zairakai/php-packages/laravel-dev-tools
[laravel-dev-tools-docs]: https://laravel-dev-tools-8745c7.gitlab.io
[js-dev-tools]: https://gitlab.com/zairakai/npm-packages/js-dev-tools
[js-dev-tools-docs]: https://js-dev-tools-3fa149.gitlab.io
[php-dev-tools]: https://github.com/Stanislas-Poisson/php-dev-tools
[base-js-dev-tools]: https://github.com/Stanislas-Poisson/js-dev-tools
[dependency-policy]: https://gitlab.com/zairakai/dependency-policy
[dependency-management]: ../policies/dependency-management.md
[php-package]: https://gitlab.com/zairakai/templates/php-package
[npm-package]: https://gitlab.com/zairakai/templates/npm-package
[laravel-13]: https://gitlab.com/zairakai/templates/laravel-13
[laravel-12]: https://gitlab.com/zairakai/templates/laravel-12
[gitignore]: ../standards/gitignore.md
[new-project]: ../gitlab/new-project.md
