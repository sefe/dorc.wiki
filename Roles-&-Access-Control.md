# Roles & Access Control

This page explains what you can see and do in DOrc, why you sometimes get
"access denied", and how to ask for more access.

It is written for users of DOrc — engineers, release managers, support — not
for people working on the DOrc codebase itself.

---

## At a glance

- Once you can sign in to DOrc, you can **see every project and every
  environment** in the system. Browsing is open by design.
- What you can **change** depends on two things:
  1. The **role** your identity provider has put you in (`Admin`, `PowerUser`,
     or none of the above).
  2. The **per-environment / per-project access** an environment owner or
     admin has granted you.
- Sensitive things — running deployments, editing variables, viewing secret
  values, changing who can do what — are gated. Everything else is visible.

---

## Roles

DOrc recognises two roles. Membership comes from your company directory
(Azure AD / Entra), not from anything you set inside DOrc.

| Role          | Who has it                                           | What it does                                                                              |
| ------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Admin**     | Platform operators of DOrc.                          | Full administrative access. Bypasses every per-project and per-environment `Write` and `Owner` check (**except `Read Secrets`**, which is always explicit). |
| **PowerUser** | Senior engineers / release managers, by group.       | May create projects and edit shared, cross-cutting reference data. Detail in the next section. |
| *(no role)*   | Everyone else who can sign in.                       | Can read everything, self-service create non-production environments, and change projects, environments, and variables they've been explicitly granted access to. |

> "No role" is not a punishment — it is the normal state for most users. You
> still get full read access (see below) and you can be granted edit/deploy
> rights on individual environments and projects.

To see which roles you currently hold, open your **profile menu in DOrc**;
the page reads them straight from your sign-in token.

---

## What a PowerUser can do

`PowerUser` is the role that sits between an ordinary signed-in user and a
platform `Admin`. It exists so that **release engineers and platform-savvy
team leads can create the things everyone else then uses** — projects,
environments, variables, scripts, daemons — without needing the much broader
`Admin` privilege.

It is important to understand what `PowerUser` is **not**: it does **not**
silently give you edit rights over every project or environment in DOrc. The
per-resource access list still applies. A PowerUser who has not been added
to a project's access list cannot edit that project, and a PowerUser who is
not on an environment's access list cannot deploy to it. The role unlocks
**creation** and **shared reference data**, not blanket access to existing
resources owned by other teams.

### Creating things a PowerUser can do

| Action                                                                  | Notes                                                                                                                        |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Create a new project**                                                | The creator is automatically added to the new project's access list with **Owner** + **Write** (`Read Secrets` is never granted implicitly). |
| **Create a new non-production environment**                             | Allowed for **any signed-in user** (self-service). Creator is added with **Owner** + **Write**.                              |
| **Create or delete a production environment**                           | **Not allowed for PowerUsers.** Only `Admin` can create or delete a production environment.                                  |
| **Clone an existing environment** (and all its variables)               | PowerUsers and Admins can clone any environment. Other users can clone any environment on which they hold **Write** or **Owner**. |
| **Create a new daemon (reference data)**                                | Allowed.                                                                                                                     |
| **Attach a daemon to a server / detach a daemon from a server**         | Allowed.                                                                                                                     |
| **Create a new variable definition** (the variable name itself)         | Allowed. Setting per-environment **values** for that variable still requires **Write** on the environment.                   |
| **Create a new permission** (used in deployment-request access flows)   | Allowed. Editing or deleting permissions afterwards is `Admin`-only.                                                         |

### Editing shared / cross-cutting reference data a PowerUser can do

These are the things that aren't tied to a single project or environment —
the catalogue of building blocks the rest of DOrc uses.

| Action                                                                          | Notes                                                                                                                            |
| ------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **Edit / delete a variable definition (a "property")**                          | PowerUsers can edit or delete any property definition. Setting the **value** on a specific environment still needs environment **Write**. |
| **Edit a script**                                                               | Allowed. Scripts are shared assets, so this is a privileged action.                                                              |
| **Edit a daemon definition**                                                    | Allowed.                                                                                                                         |
| **Edit a project**                                                              | Only if the PowerUser also has **Write** on that project's access list. The role on its own is not enough.                       |
| **Delete a project**                                                            | Same: PowerUser **and** **Write** on the project. Admins can delete unconditionally.                                             |
| **Edit a "secure" or "is array" flag on a variable definition**                 | Allowed (these flags are part of the definition, not a per-environment value).                                                   |

### What changes in the UI when you have PowerUser

Several pages disable form controls and hide buttons unless you hold either
`PowerUser` or `Admin`. Without the role you can still browse them; you
just won't see the create/edit affordances:

- **Variables page** — the *New Variable Name* field, the *Secure* checkbox
  and the *is Array* checkbox are disabled for non-PowerUsers.
- **Scripts page** — the script-edit checkbox/select is disabled.
- **Daemons page** — the create / manage-daemon buttons are hidden.
- **Environments grid** — the *Clone Environment* button is hidden unless
  you are an Admin, a PowerUser, or the owner of the source environment.
- **Projects page** — the create-new-project button is hidden.

If you expected to see one of these controls and it is greyed out or
missing, the most likely cause is that you are not in the `PowerUser`
directory group. Ask whoever administers DOrc sign-in groups in your
organisation.

### What a PowerUser still **cannot** do

- **Create production environments.** Admin only.
- **Edit, delete, or reassign access on a project, environment, variable
  value, or deployment** that the PowerUser has not been explicitly granted
  access to. The per-resource access list still applies.
- **Edit or delete permissions** (creation is allowed; modifying or
  removing existing ones is `Admin` only).
- **Override the access-control rules** that protect secrets. A PowerUser
  who does not have `Read Secrets` on an environment still cannot grant
  `Read Secrets` to anyone else.
- **Bypass the minimum environment-owner rule** — every environment must
  retain at least 1 Owner, PowerUser included.
- **Make platform-wide changes to DOrc itself** (auth config, the user list,
  global settings).

---

## What everyone can see (read access)

Once you're signed in, DOrc shows you:

- Every **project** in the system, including its components and configuration
  layout.
- Every **environment** in the system, including which servers belong to it
  and what is currently deployed there.
- Every **deployment request** and its history, audit log, and outcome.
- The **About** page and every audit page (see
  [Audit & History](Audit-and-History)).

Read access is universal. There is no concept of a "private project" or a
"hidden environment" in DOrc. Anyone in your organisation who has a DOrc
login can browse the topology.

The deliberate reason: anyone should be able to look at the system, find the
right environment, and identify the right people to talk to about it. Only
the things that *act on* the system — deploys, edits, secret values — are
gated.

---

## What requires extra access

For each project and each environment, DOrc keeps a small list of three
privileges. Any user or AD/Entra group can be granted any combination of
them.

| Privilege       | What it lets you do                                                                                       |
| --------------- | --------------------------------------------------------------------------------------------------------- |
| **Write**       | Modify the project / environment, run deployments and non-production Bundle Requests (`Make Like Prod`), clone the environment, edit its variables and components, and manage non-`Owner` / non-`Read Secrets` access list entries. |
| **Read Secrets**| **Always explicit — never implied by any other role or privilege.** Lets you decrypt and view the values of secret-typed variables (`Property.Secure = true`) attached to that environment. |
| **Owner**       | **Strict operational superset of `Write`** on both **environments** and **projects** (evaluating both direct user claims and AD/Entra group memberships, while honouring `Deny`), **plus governance actions**: granting/revoking **Owner** bits in `/AccessControl`, deleting a non-production environment, updating the primary environment owner, performing project-owner Terraform operations, and (when combined with explicit **Read Secrets**) granting/revoking **Read Secrets**. Does **not** implicitly grant **Read Secrets**. See [Feature RACI & Object Protection Matrix](Feature-RACI-and-Object-Protection-Matrix) for the complete table. |

These are independent — in particular, **Read Secrets** is never implied by
**Write**, **Owner**, **PowerUser**, or **Admin**. If you have **Owner** or
**Admin** on an environment without an explicit **Read Secrets** grant, you
can deploy and administer the environment, but secret variable values remain
masked.

### Who can edit an access list

- **Adding or removing `Write` or `Deny` entries** on an environment or
  project can be done by anyone who holds **Write** or **Owner** on that
  resource, or an **Admin**.
- **Adding, modifying, or removing `Owner` or `Deny` entries** requires being an
  existing **Owner** of that environment or project, or an **Admin**
  (**Write** alone cannot promote anyone to **Owner**, strip an existing
  **Owner**, or modify **Deny** entries).
- **Adding, modifying, or removing `Read Secrets` entries** on an environment
  requires being an **Owner** of that environment, an **Admin**, or a user with
  **Write** who **already holds explicit `Read Secrets`** on it.

---

## Environment Owners

Every environment has at least one **Owner** (with no maximum cap, and support
for AD/Entra group owners). The Owner is responsible for that environment —
they decide who can deploy to it, who can read its secrets, and who else can
administer its access list.

Rules of the road:

- An environment cannot have **zero** owners. If you try to remove the only
  owner, DOrc rejects the change.
- Multiple users or AD/Entra groups can share **Owner** on an environment.
- Ownership is changed via the access-control dialog on the environment
  page. Every change is recorded in the environment's history for audit.
- Only an existing **Owner** of the environment (including via an AD/Entra
  group) or an **Admin** can add or remove **Owner** entries — holding
  **Write** alone lets you manage **Write** entries for teammates, but does
  not let you change who is an **Owner**.

---

## How privileges are granted

You don't grant yourself access — somebody who already administers the
resource does it for you.

1. **Find the right person to ask.** For an environment, that's an existing
   **Owner**, or an **Admin**. For a project, that's anyone with **Write**
   on the project, or an **Admin**.
2. **They open the resource in DOrc**, click *Access control* (or the
   equivalent on the page), and add your user (or your AD/Entra group) to
   the list with the privileges you need.
3. **You sign out and back in** if your group membership has just changed,
   so DOrc picks up the new claims from your token. New per-resource grants
   take effect on your next request.

A note on group-based grants: DOrc matches you against the access list by
your own identity *and* by every directory group you are a member of. If
your team has a shared Entra group, granting the group is usually preferable
to granting individuals — joiners and leavers are then handled by your
directory rather than by editing every environment.

### Privilege escalation guard

Granting or revoking **Read Secrets** on an environment is gated:

- You must be an **Owner** of that environment, an **Admin**, **or** hold
  both **Write** and explicit **Read Secrets** on that environment yourself.
- Holding **Write** alone (without **Owner** and without **Read Secrets**) is
  not enough to grant or revoke **Read Secrets**.
- **Reading** secret values always requires an explicit **Read Secrets** ACL
  entry on the environment — holding **Owner** or **Admin** allows you to
  manage the ACL (which is audited), but does not decrypt secret values
  unless **Read Secrets** is explicitly ticked on your ACL entry.

DOrc rejects a disallowed grant with `403 Forbidden`. This prevents someone
who has been kept out of secrets from quietly bringing themselves — or
someone else — back in.

---

## "I want to…" — common scenarios

| You want to…                                                  | You need…                                                                                                |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Browse projects and environments                              | Just a DOrc login. No privileges required.                                                               |
| View deployment history and audit logs                        | Just a DOrc login.                                                                                       |
| Deploy a build to a non-production environment                | **Write** or **Owner** on that environment (or on the project).                                          |
| Deploy a build to a production environment                    | **Write** or **Owner** on that environment (or on the project).                                          |
| Queue a Bundle Request (Make Like Prod) on an environment     | **Write** or **Owner** on that target environment (or **Admin**), and the target environment must be **non-production**. |
| Delete an environment                                         | **Owner** of that environment (or **Admin**) — `Write` alone is not sufficient.                          |
| Approve a Production Terraform plan                           | **Write** or **Owner** on the environment (or **Admin**), **and** you must not be the user who submitted the deployment request (4-eyes rule). |
| Attach, edit, or delete a Server / Database / Container attached to environments | **Write** or **Owner** on **every** environment that resource is attached to (plus the target environment when attaching, or **Admin**). |
| Edit a project's components or scripts                        | **Write** or **Owner** on that project (or **Admin**).                                                   |
| Create a new variable definition (including `Secure = true`) or set/update a secret or non-secret variable on an environment | **Write** or **Owner** on that environment (or **PowerUser** / **Admin**). You do **not** need **Read Secrets** to create a secret variable or set its value on your environment (write-without-read), though its value stays masked on readback unless you hold explicit **Read Secrets**. |
| Edit or delete an existing global variable definition (`PUT / DELETE /Properties`) | The **PowerUser** role (or **Admin**).                                                   |
| Reveal the value of a secret variable                         | Explicit **Read Secrets** on the environment that holds it (`Read Secrets` is never implied by `Owner` or `Admin`). |
| Add a teammate with `Write` to an environment or project access list | **Write** or **Owner** on that resource, or the **Admin** role.                                   |
| Add or change an `Owner` or `Deny` entry on an environment or project | **Owner** of that resource, or the **Admin** role (`Write` alone is not enough).                 |
| Grant or revoke `Read Secrets` on an environment              | **Owner** of that environment, the **Admin** role, or a user with **Write** who **already holds explicit `Read Secrets`** on that environment. |
| Create a new project                                          | The **PowerUser** role (or **Admin**).                                                                   |
| Create a new non-production environment                       | The **PowerUser** role (or **Admin**).                                                                   |
| Create a new production environment                           | The **Admin** role.                                                                                      |
| Clone an environment                                          | **Owner** on the source environment, or the **PowerUser** / **Admin** role.                              |
| Create or edit a script / daemon                              | The **PowerUser** role (or **Admin**).                                                                   |
| Make platform-wide changes / fix anything                     | The **Admin** role.                                                                                      |

---

## Why am I getting "access denied"?

A few of the most common reasons:

- **You haven't been granted access on this specific environment / project
  yet.** Read access is automatic; write access is not. Ask an Owner or an
  Admin.
- **Your group membership changed but you haven't signed in again.**
  DOrc reads your roles and group SIDs from your sign-in token. If you were
  just added to an Entra group, you need a fresh sign-in for it to take
  effect.
- **A secret value is masked, even though you can edit the environment or just set the secret value yourself.**
  **Write** and **Read Secrets** are separate privileges: **Write** (or **Owner**) lets you create secret variables and set/update their values on your environment (write-without-read), but reading decrypted secret values always requires an explicit **Read Secrets** grant. Ask an **Owner** (or **Admin**) to grant **Read Secrets** for you.
- **You're trying to remove the last Owner of an environment.** That's
  blocked by design. Add the new Owner first, then remove the old one.
- **You're trying to grant `Read Secrets` with only `Write` access (and without holding `Read Secrets` yourself).**
  Granting or revoking **Read Secrets** requires being an **Owner** of the environment, an **Admin**, or already holding explicit **Read Secrets** (+ **Write**) on it.
- **You're trying to delete an environment with only `Write` access.** Deleting an environment requires **Owner** (or **Admin**). (Bundle Requests on non-production environments are open to both **Write** and **Owner**, and are blocked on **Production** environments.)
- **You're trying to edit or delete a Server, Database, or Container that is
  shared with another environment.** When an infrastructure record is
  attached to multiple environments, you must hold **Write** or **Owner** on
  *every* attached environment (or be **Admin**) before DOrc will allow you
  to modify or delete the shared record.

If you've checked all of the above and still can't do what you expect, the
most common diagnosis is "the access list says what it says" — open the
resource's access-control dialog and look at exactly who is on the list and
with which boxes ticked.

---

For the one-screen cheat-sheet version of this content, see
[Access Levels Cheat-Sheet](Access-Levels-Cheat-Sheet). For the complete
feature-by-feature RACI and object-protection reference across all DOrc
capabilities, see
[Feature RACI & Object Protection Matrix](Feature-RACI-and-Object-Protection-Matrix).
