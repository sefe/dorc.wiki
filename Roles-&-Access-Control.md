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
| **Admin**     | Platform operators of DOrc.                          | Full access to everything. Bypasses every per-project and per-environment check.          |
| **PowerUser** | Senior engineers / release managers, by group.       | May create things and edit shared, cross-cutting reference data. Detail in the next section. |
| *(no role)*   | Everyone else who can sign in.                       | Can read everything; can only change projects, environments and variables they've been explicitly granted access to. |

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
| **Create a new project**                                                | The creator is automatically added to the new project's access list with **Write** + **Read Secrets**, so they can populate it. |
| **Create a new non-production environment**                             | Allowed.                                                                                                                     |
| **Create a new production environment**                                 | **Not allowed for PowerUsers.** Only `Admin` can create a production environment.                                            |
| **Clone an existing environment** (and all its variables)               | PowerUsers can clone any environment. Users without the role can only clone environments on which they hold the **Owner** privilege (Write alone is not sufficient). |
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
- **Bypass the environment-owner caps** — minimum 1, maximum 2 owners per
  environment apply to everyone, PowerUser included.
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
| **Write**       | Modify the project / environment, run deployments to it, edit its variables and components.              |
| **Read Secrets**| See the values of secret-typed variables (passwords, keys, connection strings) attached to it.           |
| **Owner**       | On an **environment**: grants all **Write** and **Read Secrets** rights, **plus Owner-exclusive actions**: queuing a **Bundle Request (Make Like Prod)**, **deleting the environment**, **cloning the environment** (without the PowerUser role), and **resetting SQL account passwords on behalf of users**; also counts toward the environment's 1–2 owner cap. On a **project**: does **not** by itself grant modify or access-list-edit rights — those require **Write**; Owner instead controls who can grant **Read Secrets** on that project and perform project-owner Terraform operations. See [Feature RACI & Object Protection Matrix](Feature-RACI-and-Object-Protection-Matrix) for the complete table. |

These are independent — for example, you can have **Write** on an environment
without **Read Secrets**. You'll be able to deploy and edit, but secret
variables will appear masked.

Admins implicitly hold all three privileges on everything; they don't need
explicit grants.

### Who can edit an access list — this differs by resource type

- **Environment access lists** (including who is an Owner) can be edited by
  anyone who holds **Write** on that environment, any existing **Owner** of
  that environment, or an **Admin**. Write and Owner are two independent
  routes to the same editing right — you don't need both.
- **Project access lists** can be edited only by someone who holds **Write**
  on that project, or an **Admin**. Holding only the **Owner** privilege on
  a project, without Write, is **not** sufficient to edit that project's
  access list.

This means, in practice, that on an environment, **Write** is enough to
change who else has access (including handing over ownership) — it is not
an Owner-only or Admin-only action. On a project, only **Write** (or Admin)
edits the access list; Owner plays a different role there — see the
privilege-escalation guard below.

---

## Environment Owners

Every environment has at least one **Owner**, and at most two. The Owner is
the person responsible for that environment — they decide who can deploy to
it, who can read its secrets, and who else can administer its access list.

Rules of the road:

- An environment cannot have **zero** owners. If you try to remove the only
  owner, DOrc rejects the change.
- An environment cannot have **more than two** owners. This keeps
  responsibility clear.
- Ownership is changed via the access-control dialog on the environment
  page. Every change is recorded in the environment's history for audit.
- Anyone with **Write** on the environment can change its access list,
  including who is an Owner — changing ownership is **not** restricted to
  existing Owners and Admins, even though that's often who ends up doing it
  in practice.

There is no equivalent two-owner cap on projects — projects can have any
number of users with the **Owner** privilege.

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

Granting **Read Secrets** to someone else is gated, but the gate is
different for environments and projects:

- **On an environment**, you must already hold **Read Secrets** (or
  **Owner**, or be **Admin**) on that environment yourself before you can
  grant it to anyone else. Holding **Write** alone is not enough.
- **On a project**, you must be an **Owner** of that project, or **Admin**,
  before you can grant **Read Secrets** on it. Holding **Write** alone on a
  project is not enough to grant Read Secrets, even though Write is enough
  to edit the rest of that project's access list.

DOrc rejects a disallowed grant with an error. This prevents someone who
has been kept out of secrets from quietly bringing themselves — or someone
else — back in.

---

## "I want to…" — common scenarios

| You want to…                                                  | You need…                                                                                                |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Browse projects and environments                              | Just a DOrc login. No privileges required.                                                               |
| View deployment history and audit logs                        | Just a DOrc login.                                                                                       |
| Deploy a build to a non-production environment                | **Write** (or **Owner**) on that environment.                                                            |
| Deploy a build to a production environment                    | **Write** (or **Owner**) on that environment. (Production usually has a tighter access list — ask the env owner.) |
| Queue a Bundle Request (Make Like Prod) on an environment     | **Owner** of that target environment (or **Admin**), and the target environment must be **non-production** (`Write` alone is not sufficient). |
| Delete an environment                                         | **Owner** of that environment (or **Admin**) — `Write` alone is not sufficient.                          |
| Approve a Production Terraform plan                           | **Write** or **Owner** on the environment (or **Admin**), **and** you must not be the user who submitted the deployment request (4-eyes rule). |
| Edit or delete a Server / Database / Container attached to environments | **Write** or **Owner** on **every** environment that resource is attached to (or **Admin**).   |
| Edit a project's components or scripts                        | **Write** on that project.                                                                               |
| Add or change a non-secret variable on an environment         | **Write** on that environment.                                                                           |
| Reveal the value of a secret variable                         | **Read Secrets** (or **Owner**) on the environment that holds it.                                        |
| Add a teammate to an environment's access list                | **Write** or **Owner** on that environment, or the **Admin** role.                                        |
| Add a teammate to a project's access list                     | **Write** on that project, or the **Admin** role (project **Owner** alone is not enough).                |
| Hand environment ownership over to someone else               | **Write** or **Owner** on the environment, or the **Admin** role.                                          |
| Grant Read Secrets on an environment to someone else            | **Read Secrets** (or **Owner**) on that environment yourself first, or the **Admin** role.                |
| Grant Read Secrets on a project to someone else                 | **Owner** of that project, or the **Admin** role (project **Write** alone is not enough).                 |
| Create a new project                                          | The **PowerUser** role (or **Admin**).                                                                   |
| Create a new non-production environment                       | The **PowerUser** role (or **Admin**).                                                                   |
| Create a new production environment                           | The **Admin** role.                                                                                      |
| Clone an environment you don't own                            | The **PowerUser** role (or **Admin**).                                                                   |
| Create or edit a variable definition / script / daemon        | The **PowerUser** role (or **Admin**).                                                                   |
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
- **A secret value is masked, even though you can edit the environment.**
  **Write** and **Read Secrets** are separate privileges. Ask the Owner to
  add **Read Secrets** for you (and remember they can only do it if they
  have it themselves).
- **You're trying to remove the last Owner of an environment.** That's
  blocked by design. Add the new Owner first, then remove the old one. The
  cap is two Owners — if you already have two, remove one before adding
  another.
- **You're trying to add a third Owner to an environment.** Also blocked.
  Pick at most two.
- **You're trying to grant Read Secrets without having it yourself.** Also
  blocked. The Owner who issues the grant must hold the privilege.

- **You're trying to run a Bundle Request (`Make Like Prod`) or delete an
  environment with only `Write` access.** Even though **Write** lets you run
  normal deployments and edit variables, queuing a Bundle Request and
  deleting an environment are restricted to the environment's **Owner** (or
  an **Admin**). In addition, Bundle Requests are always blocked on
  **Production** environments.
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
