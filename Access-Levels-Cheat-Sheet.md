# Access Levels Cheat-Sheet

A one-screen summary of what an **Admin**, a **PowerUser**, and a
**standard user** can do in DOrc.

> **The full guide** — including the per-resource access list, the
> environment-owner rules and "I want to…" scenarios — is on
> [Roles & Access Control](Roles-%26-Access-Control). For the complete
> feature-by-feature RACI table and object-level protections, see
> [Feature RACI & Object Protection Matrix](Feature-RACI-and-Object-Protection-Matrix).
> This page is just the summary.

## Roles in one line

- **Admin** — platform operators. Bypass every check.
- **PowerUser** — release engineers / senior engineers, granted by
  directory group. Can create things and edit shared reference data.
- **(no role)** — every other signed-in user. Can read everything;
  needs explicit per-resource grants to change anything.

## The shape of it

| Area                        | Admin                       | PowerUser                                                  | (no role) standard user                          |
| ----------------------------- | ------------------------------ | -------------------------------------------------------------- | ---------------------------------------------------- |
| Read (projects, environments, audit, requests) | Everything.  | Everything.                                                     | Everything.                                           |
| Deploy / edit an environment or project | Any.               | Only where they hold **Write** (or **Owner** on an environment). | Only where they hold **Write** (or **Owner** on an environment). |
| Queue a Bundle Request (`Make Like Prod`) or delete an environment | Any non-prod environment (for Bundles) / Any environment (for Delete). | Only environments where they are **Owner** (**Write** alone is not enough; Bundles are blocked on Production environments). | Only environments where they are **Owner** (**Write** alone is not enough; Bundles are blocked on Production environments). |
| Edit or delete a shared Server, Database, Container, Cloud Resource, or API Registration | Any. | If unmapped: Yes (PowerUser). If mapped to environments: must hold **Write** or **Owner** on **every** mapped environment. | If mapped to environments: must hold **Write** or **Owner** on **every** mapped environment. |
| Read secret variable values  | Any environment.             | Only where they hold **Read Secrets** (or **Owner**).           | Only where they hold **Read Secrets** (or **Owner**). |
| Create projects / non-prod environments / variable definitions / scripts / daemons | Yes. | Yes.                                                            | No.                                                    |
| Create a production environment | Yes.                       | No — Admin only.                                                | No.                                                    |
| Manage an environment's access list | Any.                   | Anywhere they hold **Write** or **Owner** on that environment (can't grant `Read Secrets` without already holding it themselves). | Same as PowerUser, scoped to environments they hold **Write** or **Owner** on. |
| Manage a project's access list | Any.                        | Only projects they hold **Write** on — project **Owner** alone is not enough (can't grant `Read Secrets` on a project without being that project's **Owner**). | Same as PowerUser, scoped to projects they hold **Write** on. |

## A few rules that catch people out

- **Read access is universal.** Anyone signed in can browse every
  project and every environment, including deployment history.
- **PowerUser ≠ blanket Write.** Creating reference data does not give
  PowerUsers the right to edit any project/environment they didn't
  create — the per-resource access list still applies.
- **Production environments are Admin-only to create.**
- **Environments must have an Owner, and at most two.** You cannot
  remove the last Owner; add the new one first.
- **An environment's access list can be edited via Write *or* Owner** —
  it isn't restricted to Owners/Admins. A **project's** access list
  needs **Write** specifically; project Owner alone doesn't edit it.
- **Read Secrets cannot be granted by someone who doesn't already hold
  it** — on an environment that means Read Secrets/Owner/Admin; on a
  project it specifically means Owner or Admin (project Write alone
  isn't enough to grant it).

## Where to ask for access

- For a specific environment: anyone with **Write** or **Owner** on
  it, or an **Admin**.
- For a specific project: a user who holds **Write** on the project,
  or an **Admin** (project **Owner** alone can't edit the access
  list).
- For role membership (PowerUser, Admin): whoever administers the
  DOrc directory groups in your organisation.

After your group membership changes, **sign out and back in** so DOrc
picks up the new claims from your token.

See [Roles & Access Control](Roles-%26-Access-Control) for the full
picture.
