# Documentation Standards

> **[Handbook][handbook]** › **[Coding Standards][standards]** › Documentation

Where a fact is written, and how a project is documented. The rule is simple: **write the documentation where the code is written**, so that it cannot drift from it.

---

## Where each thing goes

| What | Where | Written by |
| :--- | :--- | :--- |
| What the project is, how to install it, a short example, the commands of development | `README.md`, on one page (see [Repository Files][repository]) | The project |
| How to do something: the requirements, the configuration, the usage | The guides, `docs/data/guides/*.md` | The project |
| What each class, method, function, component or style does | The comments of the code, shown in the reference of the site | The project, in the source |
| The rules of how we work, across the projects | This handbook | The maintainers |
| The history of a change | The commits and the merge request (see [Git Rules][git-rules]) | The author |

A fact lives in **one** place: the other pages link to it. A README that repeats the guides, or a guide that repeats the reference, is wrong as soon as one of them changes.

---

## The documentation site

A package has a documentation site, built from its repository by the dev tools and published with GitLab Pages:

- **The template of the site** (the folder `docs/`: its configuration, its scripts and its components) is published by the dev tools. A project does not edit it; it keeps its own files apart.
- **The guides** are the Markdown files of `docs/data/guides/`, with a front matter (`title`, `description`, `sidebar.order`). The home page is `docs/data/index.md`, and the data of the site (the author) are in `docs/data/site.json`.
- **The reference** is generated from the source: the classes, interfaces, traits and enums of PHP, with their methods, from their docblocks; TypeScript with TypeDoc; Vue components from their props, slots and events; SCSS from its `///` comments.
- **Versions**: the pipeline builds the site of every released version from its own tag, and the state of `main` as `next`. Only the latest version is indexed by the search engines.
- **Generated files are not committed**: the pages and the assets that the build writes are ignored (see [Gitignore][gitignore]).

Try the site before a merge request: install in the folder `docs/`, build, and serve `docs/dist`. A link or a page that breaks fails the build.

---

## Comment the code

The reference of the site is only as good as the comments of the source. For every class, interface, trait and enum, and every public method or function:

- a **summary** in one sentence: what it is for, not what the code says;
- the **parameters and the return value**, with their meaning (`@param`, `@return`), when the types do not say it;
- the **case at the edge** that a reader would not guess (an input that is refused, a default that is not the obvious one, a limit).

Write what the code does, and only that: a comment that was not checked against the code is worse than none. A method that implements an interface keeps the comment of the interface, which the site shows for it.

A Vue slot is documented in the component (`<!-- @slot ... -->`), and a SCSS function or mixin with `///`.

---

## Style of writing

- **English**, in short sentences, in the present tense.
- **No emoji and no long dash**: the hyphen only. A Markdown file keeps the two trailing spaces that are a line break.
- **The same word for the same thing** across the project and its documentation.
- **Link, do not copy**: to a policy of this handbook, to the page of another project.
- A command or a path in a code span; a block of code has its language.

Markdown is checked by markdownlint, which `make quality` runs (see [Editor Integration][editor-integration]).

---

**[Back to Coding Standards][standards]**

[handbook]: ../README.md
[standards]: ./README.md
[repository]: ./repository.md
[git-rules]: ../policies/git-rules.md
[gitignore]: ./gitignore.md
[editor-integration]: ./editor-integration.md
