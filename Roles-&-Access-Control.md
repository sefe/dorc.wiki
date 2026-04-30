This page explains what you can see and do in DORC, why you sometimes get
"access denied", and how to ask for more access.

It is written for users of DORC — engineers, release managers, support — not
for people working on the DORC codebase itself.

---

## At a glance

* Once you can sign in to DORC, you can **see every project and every
  environment** in the system. Browsing is open by design.
* What you can **change** depends on two things:
  1. The **role** your identity provider has put you in (`Admin`, `PowerUser`,
     or none of the above).
  2. The **per-environment / per-project access** an environment owner or
     admin has granted you.
* Sensitive things — running deployments, editing variables, viewing secret
  values, changing who can do what — are gated. Everything else is visible.

---

## Roles

DORC recognises two roles. Membership comes from your company directory
(Azure AD / Entra), not from anything you set inside DORC.

| Role          | Who has it                                           | What it does                                                                              |
| ------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Admin**     | Platform operators of DORC.                          | Full access to everything. Bypasses every per-project and per-environment check.          |
| **PowerUser** | Senior engineers / release managers, by group.       | May edit reference data — properties, components, scripts — that isn't tied to one project or environment. |
| *(no role)*   | Everyone else who can sign in.                       | Can read everything; can only change projects, environments and variables they've been explicitly granted access to. |

> "No role" is not a punishment — it is the normal state for most users. You
> still get full read access (see below) and you can be granted edit/deploy
> rights on individual environments and projects.

To see which roles you currently hold, open your **profile menu in DORC**;
the page reads them straight from your sign-in token.

---

## What everyone can see (read access)

Once you're signed in, DORC shows you:

* Every **project** in the system, including its components and configuration
  layout.
* Every **environment** in the system, including which servers belong to it
  and what is currently deployed there.
* Every **deployment request** and its history, audit log, and outcome.
* The **About** and **Audit** pages.

Read access is universal. There is no concept of a "private project" or a
"hidden environment" in DORC. Anyone in your organisation who has a DORC
login can browse the topology.

The deliberate reason: anyone should be able to look at the system, find the
right environment, and identify the right people to talk to about it. Only
the things that *act on* the system — deploys, edits, secret values — are
gated.

---

## What requires extra access

For each project and each environment, DORC keeps a small list of three
privileges. Any user or AD/Entra group can be granted any combination of
them.

| Privilege       | What it lets you do                                                                                       |
| --------------- | --------------------------------------------------------------------------------------------------------- |
| **Write**       | Modify the project / environment, run deployments to it, edit its variables and components.              |
| **Read Secrets**| See the values of secret-typed variables (passwords, keys, connection strings) attached to it.           |
| **Owner**       | Do everything Write does, **plus** decide who else gets which privileges. Owners administer the access list. |

These are independent — for example, you can have **Write** on an environment
without **Read Secrets**. You'll be able to deploy and edit, but secret
variables will appear masked.

Admins implicitly hold all three privileges on everything; they don't need
explicit grants.

---

## Environment Owners

Every environment has at least one **Owner**, and at most two. The Owner is
the person responsible for that environment — they decide who can deploy to
it, who can read its secrets, and who else can administer its access list.

Rules of the road:

* An environment cannot have **zero** owners. If you try to remove the only
  owner, DORC rejects the change.
* An environment cannot have **more than two** owners. This keeps
  responsibility clear.
* Ownership is changed via the access-control dialog on the environment
  page. Every change is recorded in the environment's history for audit.
* Only Admins and existing Owners can change ownership.

There is no equivalent two-owner cap on projects — projects can have any
number of users with the **Owner** privilege.

---

## How privileges are granted

You don't grant yourself access — somebody who already administers the
resource does it for you.

1. **Find the right person to ask.** For an environment, that's an existing
   **Owner**, or an **Admin**. For a project, that's anyone with the
   project's **Owner** privilege, or an **Admin**.
2. **They open the resource in DORC**, click *Access control* (or the
   equivalent on the page), and add your user (or your AD/Entra group) to
   the list with the privileges you need.
3. **You sign out and back in** if your group membership has just changed,
   so DORC picks up the new claims from your token. New per-resource grants
   take effect on your next request.

A note on group-based grants: DORC matches you against the access list by
your own identity *and* by every directory group you are a member of. If
your team has a shared Entra group, granting the group is usually preferable
to granting individuals — joiners and leavers are then handled by your
directory rather than by editing every environment.

### Privilege escalation guard

A user who does not have **Read Secrets** on an environment cannot grant
**Read Secrets** to anyone else, even if they otherwise have rights to edit
the access list. DORC blocks the change with a 403 error. This prevents an
Owner who has been kept out of secrets from quietly bringing themselves —
or someone else — back in.

---

## "I want to…" — common scenarios

| You want to…                                                  | You need…                                                                                                |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Browse projects and environments                              | Just a DORC login. No privileges required.                                                               |
| View deployment history and audit logs                        | Just a DORC login.                                                                                       |
| Deploy a build to a non-production environment                | **Write** on that environment.                                                                           |
| Deploy a build to a production environment                    | **Write** on that environment. (Production usually has a tighter access list — ask the env owner.)       |
| Edit a project's components or scripts                        | **Write** on that project.                                                                               |
| Add or change a non-secret variable on an environment         | **Write** on that environment.                                                                           |
| Reveal the value of a secret variable                         | **Read Secrets** (or **Owner**) on the environment that holds it.                                        |
| Add a teammate to an environment's access list                | **Owner** on that environment, or the **Admin** role.                                                    |
| Hand environment ownership over to someone else               | **Owner** on the environment, or the **Admin** role.                                                     |
| Edit reference data (global properties, shared scripts, etc.) | The **PowerUser** role (or **Admin**).                                                                   |
| Make platform-wide changes / fix anything                     | The **Admin** role.                                                                                      |

---

## Why am I getting "access denied"?

A few of the most common reasons:

* **You haven't been granted access on this specific environment / project
  yet.** Read access is automatic; write access is not. Ask an Owner or an
  Admin.
* **Your group membership changed but you haven't signed in again.**
  DORC reads your roles and group SIDs from your sign-in token. If you were
  just added to an Entra group, you need a fresh sign-in for it to take
  effect.
* **A secret value is masked, even though you can edit the environment.**
  **Write** and **Read Secrets** are separate privileges. Ask the Owner to
  add **Read Secrets** for you (and remember they can only do it if they
  have it themselves).
* **You're trying to remove the last Owner of an environment.** That's
  blocked by design. Add the new Owner first, then remove the old one. The
  cap is two Owners — if you already have two, remove one before adding
  another.
* **You're trying to add a third Owner to an environment.** Also blocked.
  Pick at most two.
* **You're trying to grant Read Secrets without having it yourself.** Also
  blocked. The Owner who issues the grant must hold the privilege.

If you've checked all of the above and still can't do what you expect, the
most common diagnosis is "the access list says what it says" — open the
resource's access-control dialog and look at exactly who is on the list and
with which boxes ticked.

---

## Quick reference

```text
Roles (from your directory):
    Admin      — platform-wide; bypasses every check
    PowerUser  — edit shared reference data
    (none)     — read-only by default; gain access per-resource

Per-project / per-environment privileges (granted by Owners / Admins):
    Write          — modify, deploy, edit variables
    Read Secrets   — see secret values
    Owner          — administer the access list itself

Read access:
    Universal for any signed-in user.

Environment ownership:
    Minimum 1 owner, maximum 2 owners.
    Changing ownership writes to the environment's history.
```
