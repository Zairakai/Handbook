# Docker Standards

> **[Handbook][handbook]** › **[Coding Standards][standards]** › Docker

The rules of the Dockerfile and of the repository of a Docker image. The images of the group (`zairakai/php`, `zairakai/node`, the tooling image) follow them, and a new image starts from one of them.

---

## The Dockerfile

- **A small base**: an Alpine image, the official one of the language, at a pinned version (`ARG PHP_VERSION=8.4`).
- **Multi-stage**: one `base` stage with what every use needs, then one stage for each use: `prod` to run, `dev` with the debugging tools, `test` with the coverage. The `dev` and `test` stages come from `base`, never from `prod`.
- **A non-root user** in the final stage. The Dockerfile goes back to `root` only to install a tool in `dev` or `test`, then switches back to the user.
- **A health check** (`HEALTHCHECK`) in the `base` stage, with its interval, timeout, start period and retries.
- **Pin what you install**: the version of every tool and extension is an `ARG` at the top of the file, which the CI can check. An unpinned `latest` is for a development stack only (see [Dependency Management][dependency-management]).
- **No cache left behind**: `apk add --no-cache`, and the build dependencies installed as a virtual package (`--virtual .build-deps`) and removed in the same `RUN`.
- **Labels and build arguments**: the image says its stage, its version, its commit and its build date (`IMAGE_VERSION`, `GIT_COMMIT`, `BUILD_DATE`).
- **An entrypoint script** for what must happen at start, kept short and checked by ShellCheck (see [Bash][bash]).

---

## Never in an image

- A secret, in a layer, an `ARG` or an `ENV` (see [Secrets and Tokens][secrets]).
- `curl | sh` from a moving branch: use the official image at a pinned tag, or a pinned release (see [CI Pipelines][ci-pipelines]).
- The root user as the user of the final stage.

---

## The repository

- **Build with Kaniko**, never Docker-in-Docker (see [CI Pipelines][ci-pipelines]). A merge request that changes what the image contains builds it without push, so that a broken build shows before the tag.
- **The checks of the pipeline**: Hadolint for the Dockerfile, ShellCheck for the scripts, the secret detection, a BATS test of the image, and a Trivy scan of the vulnerabilities.
- **The tools of the CI are pinned** as variables of the group (`HADOLINT_IMAGE`, `KANIKO_IMAGE`, `TRIVY_VERSION` and the others), never in the pipeline file.
- **Tags** follow [Versioning][versioning]: the version of the base image they contain, and a revision when only the image changes.
- **The images are rebuilt** when their base image or a pinned tool has a new release. The rebuild is automatic and its tag is signed.
- The registry of the project is used as a cache: it is enabled on the image repositories only (see [Project Settings][project]).

---

**[Back to Coding Standards][standards]**

[handbook]: ../README.md
[standards]: ./README.md
[dependency-management]: ../policies/dependency-management.md
[bash]: ./bash.md
[secrets]: ../policies/secrets.md
[ci-pipelines]: ../policies/ci-pipelines.md
[versioning]: ../policies/versioning.md
[project]: ../gitlab/project.md
