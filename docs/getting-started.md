# Getting Started

> **[Handbook][handbook]** › **[Decisions & Quick References][docs]** › Getting Started

Your first day on a Zairakai project, in order.

---

## 1. Your accounts

- A GitLab account with **two-factor authentication**: the group requires it for every member.
- A **signing key** set in your GitLab profile and in git: your commits and your tags are signed (see [Git Rules][git-rules]).
- A role in the project: Developer to propose a change, Maintainer to merge, tag and release.

---

## 2. Read

In this order, about half an hour:

1. the README of the project: what it is and how to install it;
2. [Contributing][contributing]: the workflow in seven steps;
3. [Git Rules][git-rules]: the commit, the branch, the ticket number;
4. [Pull Requests][pull-requests]: the title, the description, the merge.

---

## 3. Set up

1. Clone the project and install the dependencies: the dev tools publish their files at the install (see [Tools and templates][tools]).
2. Enable the git hooks: `make install-hooks`.
3. Run `make quality` and `make test`. Both must pass on a fresh clone: if not, tell the maintainers before you change anything.

---

## 4. Your first change

1. Pick a ticket, or open one (see [Tickets][tickets]).
2. Branch from `develop` (or from `main` in a project without `develop`): `feature/#42-short-name`.
3. Commit with the ticket number and a Conventional Commits message, signed. The hooks check the format and the quality.
4. Push. The hook runs the quality gate before it lets the push go.
5. Open a merge request into `develop`, with a **Summary** (see [Pull Requests][pull-requests]). Wait for the pipeline to be green.
6. A maintainer merges. You do not merge your own request, and you never tag.

---

## Where to look

| You want to | Read |
| :--- | :--- |
| Know how to write the code | [Coding Standards][standards] |
| Write a commit, a branch or a ticket | [Git Rules][git-rules], [Tickets][tickets] |
| Set up a repository | [New Project][new-project] |
| Know why a package is not updated | [Tools and templates][tools] |
| Report a vulnerability | [Security][security] |
| Handle an incident | [Incidents][incidents] |

Ask a question by opening an issue in the project.

---

**[Back to Decisions & Quick References][docs]**

[handbook]: ../README.md
[docs]: ./README.md
[contributing]: ../CONTRIBUTING.md
[git-rules]: ../policies/git-rules.md
[pull-requests]: ../policies/pull-requests.md
[tickets]: ../policies/tickets.md
[tools]: ../tools/README.md
[standards]: ../standards/README.md
[new-project]: ../gitlab/new-project.md
[security]: ../SECURITY.md
[incidents]: ../policies/incidents.md
