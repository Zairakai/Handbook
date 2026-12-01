# Repository Files

> **[Handbook][handbook]** › **[Coding Standards][standards]** › Repository Files

The files that a repository has, whatever its language. Most of them are published by the dev tools: do not write them by hand, and change one only where this page says the project may.

---

## The files

| File | What it is | Source |
| :--- | :--- | :--- |
| `README.md` | The front page: see [README](#readme) | Written by the project |
| `LICENSE` | The license of the project (MIT for the packages) | Dev tools |
| `SECURITY.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` | The governance files, which refer to the global policies of this handbook | Dev tools or the template |
| `.editorconfig` | Indentation, line endings, charset: see [EditorConfig][editorconfig] | Dev tools |
| `.gitattributes` | Line endings, diffs, binary files and the archive: see [below](#gitattributes) | Dev tools |
| `.gitignore` | What Git never tracks: see [Gitignore][gitignore] | Template, then the project |
| `Makefile` | The `make` targets of the quality gate and the tests | Dev tools |
| `.gitlab-ci.yml` | Includes the shared pipeline with a `ref:` pinned to a tag | Dev tools |
| `config/dev-tools/` | The configuration of every tool, one file per tool, edited by the project | Dev tools, then the project |
| `.markdownlint.json`, `.markdownlintignore` and, for an npm project, the other editor files and `.npmrc` | What an editor reads, and the npm settings | Dev tools |
| `.dependency-update.json` | The exceptions of the automatic updates (`reject`, `cooldown`, `tag`, `cascade`) | The project |
| `assets/` | The banner and the icon: see [Assets](#assets) | The project |
| `composer.json` or `package.json`, and the lock file | The manifest and the lock file, both committed | The project |

What a repository does **not** commit: the folders of your editor (`.idea/`, `.vscode/`), the files of the AI assistants, `.env` and the generated output. They are in the standard block of [Gitignore][gitignore].

---

## README

The README is one page. It holds, in this order:

1. the **banner** (`assets/banner.png`), written with its full address on the forge so that it also shows on a mirror;
2. the title and the **badges** (pipelines of `main` and `develop`, coverage, release, registry, license, the versions of PHP or Node);
3. one paragraph: what it is and for whom;
4. the features, a link to the documentation, the installation, a short example and the development commands (`make quality`, `make test`).

Long material goes to the documentation site or to `docs/` (see [Documentation][documentation]), never to a README that scrolls for pages. Markdown has no emoji and no long dash, only the hyphen, and keeps its two trailing spaces where they are a line break.

---

## .gitattributes

The file published by the dev tools does four things:

- **Line endings**: everything is text and normalized to LF (`* text=auto eol=lf`).
- **Diffs**: readable diffs for Markdown (`*.md diff=markdown`) and PHP (`*.php diff=php`).
- **Binary files**: images and fonts (`png`, `jpg`, `gif`, `ico`, `woff`, `woff2`, `ttf`, `eot`) are binary. SVG stays text, so that it keeps its diffs.
- **The archive** (`git archive`, which Composer uses for a package): the development files are left out with `export-ignore`. A package ships `src/` and `composer.json`, and not `assets/`, `config/`, `docs/`, `tests/`, the governance files, the Makefile, the lock file and the files of the tools.

A project adds its own `export-ignore` line for a file that it has and the template does not know. The line endings and the binary rules stay.

---

## Assets

The banner and the icon of a project are in `assets/`, in three formats each:

| File | Size | Formats |
| :--- | :--- | :--- |
| `banner` | 1280 x 640 | `.svg`, `.png`, `.webp` |
| `icon` | 512 x 512 | `.svg`, `.png`, `.webp` |

The README shows the banner, and the profile of the group shows the icon of each project. `assets/` is left out of the archive of a package.

---

**[Back to Coding Standards][standards]**

[handbook]: ../README.md
[standards]: ./README.md
[editorconfig]: ./editorconfig.md
[gitignore]: ./gitignore.md
[documentation]: ./documentation.md
