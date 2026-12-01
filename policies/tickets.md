# Tickets

> **[Handbook][handbook]** › **[Policies][policies]** › Tickets

How to write and handle a ticket (a GitLab issue). The types, the titles of epics and tasks and the boards are in [Work Items][work-items]; the labels are in [Labels][labels].

---

## One ticket, one outcome

A ticket has **one outcome** that can be checked. It maps one to one with a branch and a merge request: the number of the ticket is in the branch (`feature/#42-user-authentication`) and in every commit (see [Git Rules][git-rules]). Work that has two outcomes is two tickets.

---

## Title

Imperative, and the **outcome**, not the solution: `Add PDF export for CV profiles`, not `PDF stuff`. The rules of [Work Items][work-items] apply.

---

## Description

Only the **Summary** is always required. The other sections come when they help, in this order:

1. **Summary** (required): what is wanted and why, in a few lines.
2. **Scope**: what is in, as a short list.
3. **Not in scope**: what is left out on purpose, so that nobody adds it by surprise.
4. **Links**: the tickets, the merge requests or the documents that give the context.

A long description lives in a file (`--description` with `glab issue create` takes the text of a file), not in a one-line command.

---

## Labels and assignee

Set these when you create the ticket:

- one `Kind::` label (the type of work, aligned with the type of commit);
- the `Area::` labels that apply, and a `Priority::` label when the urgency matters;
- the `Status::` label follows the board (see [Work Items][work-items]).

Use the labels that already exist, and never create one in a project (see [Labels][labels]). Assign the person who does the work.

---

## Closing

- A merge request that completes the ticket says `Closes #N` in its description. GitLab reads it only on the default branch: a request into `develop` does not close the ticket, so it closes when the release reaches `main`, or by hand (see [Pull Requests][pull-requests]).
- A ticket that is not done is closed with one of the labels `Duplicate`, `Invalid` or `Wontfix`, and a line that says why.

---

## Special tickets

- **Tickets of the automation** (an advisory found by the daily audit, an update that needs a hand) are opened by a scheduled job and carry the label `Automated`. Treat them like any other ticket (see [Dependency Management][dependency-management]).
- **Reports of a vulnerability** arrive by the Service Desk of the project, as confidential tickets. Do not make them public before the fix (see [Security][security]).

---

**[Back to Policies][policies]**

[handbook]: ../README.md
[policies]: ./README.md
[work-items]: ../gitlab/work-items.md
[labels]: ../gitlab/labels.md
[git-rules]: ./git-rules.md
[pull-requests]: ./pull-requests.md
[dependency-management]: ./dependency-management.md
[security]: ../SECURITY.md
