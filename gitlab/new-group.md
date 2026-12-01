# New Group

> **[Handbook][handbook]** › **[GitLab Configuration][gitlab]** › New Group

The method to create a subgroup and set it up, step by step. A subgroup holds projects of one kind (the packages of one ecosystem, the images, the courses). It inherits the settings of the root group, so most of the work is to check that nothing was lost on the way. The settings are in [Group Settings][group] and [Subgroup Settings][subgroup]; to create a project in it, see [New Project][new-project].

---

## Before you start

- You are an **Owner** of the root group: only an owner creates a subgroup.
- You know what the subgroup holds, its name (kebab-case) and its visibility: public, as in [Subgroup Settings][subgroup], or private for what must not be seen.
- You know what its projects need that the others do not: a registry, a secret to publish, labels of their own.

---

## Step 1: create the subgroup

Create it under the root group, with the name and the visibility decided above. Do not change anything else yet.

---

## Step 2: check what it inherits

A subgroup inherits these settings. Check each one in **Settings > General** of the subgroup (or with `glab api groups/<path>`):

| Setting | Expected |
| :--- | :--- |
| Two-factor authentication | required for all users, with a delay of 48 hours |
| Projects shared with other groups | not allowed |
| Group mentions | disabled |
| Who creates projects | Maintainers |
| Who creates subgroups | Owners |
| Instance runners | disabled, and the project may override |
| Initial default branch | `main`, protected: push and merge for Maintainers |
| Package forwarding and duplicate packages | disabled |

A value that differs is a decision, or a loss: fix it, or write why in [Subgroup Settings][subgroup].

---

## Step 3: variables

A subgroup has **no variable** unless its projects need a secret that the others do not (for example the credentials of a registry). The variables of the root group are already inherited.

If it needs one: create it on the subgroup, **protected** and **masked**, and never on a project. Add it to the table of [Subgroup Settings][subgroup] with what it is for. The value is never written in the handbook or in a README.

---

## Step 4: labels

The labels of the root group apply to the subgroup. If its projects share domains that the main labels do not cover (the tools of an ecosystem, the images), create `Area::` labels **on the subgroup**, each with a description and a color that no other label uses. Add them to [Labels][labels] in the same change.

A project never creates a label: it uses the ones of its groups.

---

## Step 5: the profile of the group

Each group has a project named `gitlab-profile`, whose `README.md` is the page of the group. Create it from the profile of another subgroup, and set it up differently from a code project:

| Setting | Value |
| :--- | :--- |
| Visibility | the one of the group |
| Issues, merge requests, CI/CD, releases, Pages, wiki, snippets | disabled |
| Analytics, Security and compliance | disabled |
| Request access | disabled |
| `main` | the maintainers push to it directly (the one exception of the [Default Branch Policy][default-branch]) |

Its content: the **banner** and the icon of the group in `assets/` (see [Repository Files][repository]), a short description, the table of its projects with their icon, their registry badge and their documentation, how to install, and the statistics cards. The cards of every group (`stats.svg` and `top-langs.svg`) are in the folder `assets/groups/<group>/` of the profile of the root group: add the ones of the new group there.

---

## Step 6: update the handbook

- [Subgroup Settings][subgroup]: its variables and any override.
- [Labels][labels]: its own labels.
- [Project Settings][project]: the features that its projects enable (package registry, container registry, Pages).
- [New Project][new-project]: a row in the table that tells where a project goes.

---

## Step 7: verify

| Check | Expected |
| :--- | :--- |
| `glab api groups/<path>` | `require_two_factor_authentication` is true, `share_with_group_lock` is true, `mentions_disabled` is true |
| A variable of the subgroup | protected and masked |
| The profile project | its features are disabled, and its README shows the banner |
| A project created in it | inherits the labels and the variables, and its `main` is protected |

---

**[Back to GitLab Configuration][gitlab]**

[handbook]: ../README.md
[gitlab]: ./README.md
[group]: ./group.md
[subgroup]: ./subgroup.md
[project]: ./project.md
[labels]: ./labels.md
[new-project]: ./new-project.md
[default-branch]: ../docs/default-branch-policy.md
[repository]: ../standards/repository.md
