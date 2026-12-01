# Secrets and Tokens

> **[Handbook][handbook]** › **[Policies][policies]** › Secrets and Tokens

How secrets are kept, renewed and revoked. A secret is a token, a password, a private key or anything that gives access.

---

## Where a secret lives

- **In a CI/CD variable of a group**: protected and masked, never on a project (see [Group Settings][group] and [Subgroup Settings][subgroup]). Only a protected branch or tag reads a protected variable, which is why a release is made from `main` with a tag.
- **Never** in the repository, in a pipeline file, in a Dockerfile, in a README, in an issue or in a merge request. A `.env.example` holds the names and no value; `.env` is ignored (see [Gitignore][gitignore]).
- **Never displayed**: a variable that holds a secret is masked, so that the logs of a job do not show it. Do not print a variable in a job to look at it.
- The secret detection of the shared pipeline looks for a secret in what is pushed: a finding is fixed, not skipped (see [CI Pipelines][ci-pipelines]).

---

## Avoid the secret when you can

- **npm** packages are published by **trusted publishing**: npm trusts the project and the publication job, and an OIDC token authenticates it. No npm token exists (see [Versioning][versioning]).
- The commits and the tags of the automation are **signed** with a dedicated key, kept as a protected and masked variable. Without the key the tool stops: there is no unsigned tag.
- A token that a person needs only once, for a setup, is revoked right after.

---

## A token has a scope and an expiry

- **The smallest scope** that does the job, on the smallest set of projects. A token that reads is not a token that writes.
- **An expiry date**, always: the group requires one for its service accounts (see [Group Settings][group]). The date is tracked, and the token is renewed **before** it expires, so that the automation never stops on an expired token.
- **One token for one use.** A token that two systems share cannot be revoked without stopping both.
- A registry or a forge can deactivate a token by itself after a notice of vulnerability. Read the notice, then renew the token with a new expiry.

---

## When a secret leaks

A secret that was pushed, pasted in a ticket or printed in a log is **compromised**, even if it was removed a minute later.

1. **Revoke it now**, and create the replacement. Revoking comes first, before any cleaning.
2. **Look at its use** since the leak: the audit events of GitLab, the logs of the service that it opens.
3. **Tell the maintainers.** Removing a secret from the history means rewriting it, which needs a force push, which is forbidden on `main` and `develop`. The maintainers decide it, and lift the protection for that one operation (see [Default Branch Policy][default-branch]).
4. **Write what happened** in the ticket of the incident, without the value of the secret.

A vulnerability in a project of ours is reported by the channels of [Security][security], never in a public issue.

---

**[Back to Policies][policies]**

[handbook]: ../README.md
[policies]: ./README.md
[group]: ../gitlab/group.md
[subgroup]: ../gitlab/subgroup.md
[gitignore]: ../standards/gitignore.md
[ci-pipelines]: ./ci-pipelines.md
[versioning]: ./versioning.md
[default-branch]: ../docs/default-branch-policy.md
[security]: ../SECURITY.md
