# Incidents

> **[Handbook][handbook]** › **[Policies][policies]** › Incidents

What to do when something is wrong **now**: a published version that is faulty or vulnerable, a secret that leaked, an automation that misbehaves, a pipeline that blocks a release. The normal flow is too slow for it, so it has its own order. Do the steps in this order, and write what you do in the ticket.

---

## Severity

A vulnerability follows the timeline of [Security][security] (acknowledgment and fix target by severity). Any other incident is judged with the same four levels:

| Severity | Meaning |
| :--- | :--- |
| **CRITICAL** | Users are harmed or data is exposed, and it is happening now |
| **HIGH** | A published version is wrong for most users, or a release is blocked |
| **MEDIUM** | A defect with a workaround |
| **LOW** | A defect that does not stop anyone |

---

## 1. Report

Open a ticket (confidential when it is about security) with `Kind::Bug` or `Kind::Security`, a `Priority::` label from the severity, and the `Area::` that applies (see [Tickets][tickets]). A vulnerability reported by someone else arrives by the Service Desk of the project, and stays confidential. The automation also opens its own tickets (see [Tickets][tickets]).

---

## 2. Contain

Stop what makes it worse **before** fixing it:

- a leaked secret is **revoked now** (see [Secrets and Tokens][secrets]);
- a misbehaving automation is paused (its schedule, its trigger);
- a faulty release is not moved or reused: **a published tag is never changed**. The faulty version is replaced by a new one, and the wrong one is removed (see [Versioning][versioning]).

---

## 3. Fix

- Branch `hotfix/#TICKET-name` **from `main`** (see [Git Rules][git-rules]).
- The normal quality gate applies: the pipeline is green before the merge. An incident does not skip it.
- The merge request goes into `main`. The **same branch** is merged into `develop` by its own request, because `main` is never merged back into `develop` (see [Pull Requests][pull-requests]).

---

## 4. Release

A maintainer tags `main` with the next version, annotated and signed: PATCH for a fix (see [Versioning][versioning]). Check that the pipeline of the tag published it, then that the registry has the version.

The projects that use the package are updated by the cascade once the version is on the registry: check that it ran, and that the dependents took the fix (see [Dependency Management][dependency-management]).

---

## 5. Tell

- The release has its body, built from the commits: the fix is named in the commit and the merge request.
- For a vulnerability, publish the details **after** the fix is released, never before (see [Security][security]).
- Say it in the ticket: what happened, when it started, when it stopped.

---

## 6. Learn

Within a few days, write in the ticket, without any secret value:

- the **timeline** (detected, contained, fixed, released);
- the **cause**, not the person;
- what changes so that it cannot happen again: a test, a check in the pipeline, a rule of this handbook.

The ticket is closed when that change exists, not when the fix is released.

---

**[Back to Policies][policies]**

[handbook]: ../README.md
[policies]: ./README.md
[security]: ../SECURITY.md
[tickets]: ./tickets.md
[secrets]: ./secrets.md
[versioning]: ./versioning.md
[git-rules]: ./git-rules.md
[pull-requests]: ./pull-requests.md
[dependency-management]: ./dependency-management.md
