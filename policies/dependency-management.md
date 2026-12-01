# Dependency Management

> **[Handbook][handbook]** › **[Policies][policies]** › Dependency Management

Keeping dependencies up to date reduces security vulnerabilities, ensures compatibility and brings the bug fixes of the upstream projects. The updates are automatic: this page says the rules and the commands for what is done by hand. How the update tools work is in the documentation of the dev tools (see [Tools and templates][tools]).

---

## Strategy

### Patch and minor updates

They are applied by the automatic update (see below), and right away for a security advisory. A new version waits 3 days before it is adopted.

### Major updates

A major update is **never merged automatically**: a merge request stays open until someone does it by hand.

- Read the changelog or the migration guide before upgrading.
- Work on a dedicated branch: `chore/#TICKET-upgrade-package-name`.
- Run the quality gate and the tests after upgrading (`make quality`).
- Update the baseline of PHPStan only for errors that were already there.

### The dev-tools packages

`zairakai/laravel-dev-tools` and `@zairakai/js-dev-tools` are updated like any other dependency, and the `ref:` of the `include:` of `.gitlab-ci.yml` follows the version of the installed package. Read the diff of `.gitlab-ci.yml` in the merge request.

The files published in `config/dev-tools/` (and the like) are copies owned by the project: they hold its own settings. When the setup runs again, a file that the project changed is kept, and `--force` replaces it after a copy in `.dev-tools-backup/`. `make setup-check` lists what differs from the version of the tools.

---

## Commands

| What | PHP (Composer) | JavaScript (npm) |
| :--- | :--- | :--- |
| Outdated direct dependencies | `composer outdated --direct` | `make outdated` |
| Update everything | `composer update -W` | `npm update` |
| Update one package | `composer update vendor/package` | `npm update package` |
| Security audit | `make security-audit` | `make security-audit` |

`make security-audit` runs on every pipeline, for information: the job shows an advisory that is high or critical and does not block the merge or the publication of a tag, the daily audit takes care of it. An advisory of an unknown severity counts as a medium one.

---

## Automated updates

- **Two triggers, so one can fail**: the cascade starts the update as soon as a new version is published, and a weekly schedule of each project catches up if a trigger was missed. The update does nothing when it is already done.
- **Prepare, test, publish**: the update is applied on a branch, then the quality gate and the tests run. If everything is green, the merge request is merged and the tag is made. If anything fails, or if a major version is needed, the merge request stays open and nothing is published.
- **A cooling period of 3 days** (`cooldown`) applies to the new versions of the dependencies, so that a compromised release is not published automatically.
- **Cascade**: once a new version is available on Packagist or npm, the projects that use it are updated. They are found through the GitLab API in the groups `npm-packages` and `php-packages`, so there is no list to maintain. The chains are `php-dev-tools`, then `laravel-dev-tools`, then the Laravel packages, and `@stanislas-poisson/js-dev-tools`, then `@zairakai/js-dev-tools`, then the JavaScript packages.
- **Tag only when the published ranges change** (see [Versioning][versioning]): the dev-tools packages get a MINOR, the other packages a PATCH. A consumer that only has the dev tools in `devDependencies` is updated and merged but not tagged.
- **Signed**: the commits and the tags of the automation are signed with a dedicated key. Without it the tool stops: there is no unsigned tag.
- **The exceptions live in the project**: the file `.dependency-update.json` lists what must not be updated (`reject`, with the reason), the `cooldown`, the tag policy (`tag.when`, `tag.level`) and the groups of the `cascade`.
- **The dependency policy**: the repository [zairakai/dependency-policy][dependency-policy] lists, in `node.json` and `php.json`, the packages that no project updates yet, with the reason, the date and, when it can be checked, the condition that lifts the block. The update tools read it at each run, so a rule changes without a release of the tools. If the file cannot be read, the update stops instead of going on blindly.
- **The base tools on GitHub** (`stanislas-poisson/php-dev-tools`, `@stanislas-poisson/js-dev-tools`) keep Dependabot, which proposes the updates and raises the alerts, and follow the same policy.
- **Security advisories**: a daily job looks for them in every project, with one issue per advisory (the priority comes from the severity) and one notification per audit.

---

## Runtimes

### Node.js

Use the current **LTS** line (24 at the time of writing), never an odd-numbered release. Set it in:

- `engines.node` of the `package.json`,
- the Docker image (`zairakai/node`) and the variables of the CI.

A new LTS line is adopted once the Docker images are published on it. The previous line is dropped when it reaches end of life. Moving the minimum Node version of a published package is a compatibility change: release it on purpose (see [Versioning][versioning]).

### PHP

PHP has no LTS. Use the oldest version still receiving **active support** that all our packages accept (8.4 at the time of writing), and move all projects together when we change.

### Laravel

Move an application to a new Laravel major **only when every package it uses supports it**. Check it before starting, in a copy of the project:

```bash
composer require "laravel/framework:^13.0" -W --dry-run
```

Packages we own declare the majors they support (`^12.0 || ^13.0`) as soon as their tests pass on all of them. We support only the Laravel majors that still receive security fixes: dropping one when its security support ends is a MAJOR release of the packages (see [Versioning][versioning]). If a third party package blocks, stay on the current major and update only within it. For the move itself: one branch, `composer update -W`, the tests, the quality gate and `composer audit`.

---

## Docker images and services

- **Our images** (`zairakai/php`, `zairakai/node`) are rebuilt and tagged when their base image, their pinned tools or their Dockerfile change. Tags are `X.Y.Z` (see [Versioning][versioning]).
- **Pin what we depend on**: the tools of the CI are pinned to an exact version in the CI variables. Review them at each release of the images.
- **Services of a development stack** (`docker-compose.yml` and `.env.example`):
  - Prefer the current stable or **LTS** line.
  - `latest` is accepted only for tools with no data and no compatibility risk.
  - Check that the image is still published and maintained.
  - A major upgrade of a database may need a new volume: document it in the merge request.
- Test the change for real: `docker compose config`, start the services, and a round trip for each service.

---

**[Back to Policies][policies]**

[handbook]: ../README.md
[policies]: ./README.md
[tools]: ../tools/README.md
[versioning]: ./versioning.md
[dependency-policy]: https://gitlab.com/zairakai/dependency-policy
