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

- **Admin** — platform operators. Bypass every write/owner check (**except `Read Secrets`**, which is always explicit).
- **PowerUser** — release engineers / senior engineers, granted by
  directory group. Can create projects, variable definitions, and shared reference data.
- **(no role)** — every other signed-in user. Can read everything, self-service create variable definitions and set secret/non-secret variable values on environments where they hold **Write** or **Owner**, and needs explicit per-resource grants to change existing resources or read secrets.

## The shape of it

| Area                        | Admin                       | PowerUser                                                  | (no role) standard user                          |
| ----------------------------- | ------------------------------ | -------------------------------------------------------------- | ---------------------------------------------------- |
| Read (projects, environments, audit, requests) | Everything.  | Everything.                                                     | Everything.                                           |
| Deploy / edit an environment or project | Any.               | Only where they hold **Write** or **Owner**.                    | Only where they hold **Write** or **Owner**.          |
| Queue a Bundle Request (`Make Like Prod`) | Any non-prod environment (blocked on Production environments). | Only non-prod environments where they hold **Write** or **Owner**. | Only non-prod environments where they hold **Write** or **Owner**. |
| Delete an environment | Any environment. | Only environments where they are **Owner** (**Write** alone is not enough). | Only environments where they are **Owner** (**Write** alone is not enough). |
| Attach, edit, or delete a shared Server, Database, Container, Cloud Resource, or API Registration | Any. | If unmapped: Yes (PowerUser). If mapped to environments: must hold **Write** or **Owner** on **every** mapped environment (plus the target environment when attaching). | If mapped to environments: must hold **Write** or **Owner** on **every** mapped environment (plus the target environment when attaching). |
| Read secret variable values (`Property.Secure = true`) | Only where they hold an **explicit `Read Secrets`** ACL grant (`Admin` does not imply `Read Secrets`). | Only where they hold an **explicit `Read Secrets`** ACL grant (`Owner` does not imply `Read Secrets`). | Only where they hold an **explicit `Read Secrets`** ACL grant (`Owner` does not imply `Read Secrets`). |
| Create variable definitions (`POST /Properties`, including `Secure = true`) & set environment variable values (including write-without-read secrets) | Yes. | Yes (and can edit/delete global variable definitions). | **Yes** on environments where they hold **Write** or **Owner** (can create new variable definitions and set secret values without `Read Secrets`, though secret values remain masked on readback unless they hold explicit `Read Secrets`). |
| Create a non-production environment | Yes. | Yes. | No (PowerUser or Admin; or **Clone** an environment where they are **Owner**). |
| Create projects / scripts / daemons | Yes. | Yes.                                                            | No.                                                    |
| Create a production environment | Yes.             | No — Admin only.                                                | No — Admin only.                                       |
| Manage an environment's access list | Any.                   | Anywhere they hold **Write** or **Owner** on that environment (only **Owner** or **Admin** can change **Owner** or **Deny** bits; granting/revoking `Read Secrets` requires **Owner**, **Admin**, or existing `Read Secrets` + **Write**). | Same as PowerUser, scoped to environments they hold **Write** or **Owner** on. |
| Manage a project's access list | Any.                        | Anywhere they hold **Write** or **Owner** on that project (only **Owner** or **Admin** can change **Owner** or **Deny** bits; `Read Secrets` is not applicable to projects). | Same as PowerUser, scoped to projects they hold **Write** or **Owner** on. |

## A few rules that catch people out

- **Read access is universal.** Anyone signed in can browse every
  project and every environment, including deployment history.
- **`Read Secrets` is always explicit — never implied.** Neither `Admin`,
  `PowerUser`, `Owner`, nor `Write` implicitly decrypts secret variable
  values. A principal (or one of their AD/Entra groups) must hold an
  explicit `Read Secrets` ACL entry with `Deny == 0`.
- **PowerUser ≠ blanket Write.** Creating reference data does not give
  PowerUsers the right to edit any project/environment they didn't
  create — the per-resource access list still applies.
- **Users with `Write` or `Owner` on an environment can create new variable definitions and set secret variable values without holding `Read Secrets` (write-without-read)** — the secret value is stored encrypted and masked on readback unless they hold explicit `Read Secrets`.
- **Environments must always have at least one Owner.** You cannot
  remove the last Owner; add the new one first. There is no upper cap on
  the number of Owners.
- **Owner is a strict operational superset of Write on both environments and projects** (including AD/Entra group owners). However, **Write alone cannot self-promote to Owner** or remove an existing Owner — only an **Owner** or **Admin** can modify `Owner` bits.
- **`Read Secrets` on an environment can only be granted or revoked by an `Owner`, an `Admin`, or a user who already holds explicit `Read Secrets` (+ `Write`)** on that environment (`Write` alone cannot grant or revoke `Read Secrets`).

## Where to ask for access

- For `Write` on a specific environment or project: anyone with **Write** or **Owner** on it, or an **Admin**.
- For `Owner` on a specific environment or project: an existing **Owner** of that resource, or an **Admin**.
- For `Read Secrets` on a specific environment: an **Owner** of that environment, an existing **Read Secrets** + **Write** holder, or an **Admin**.
- For role membership (PowerUser, Admin): whoever administers the
  DOrc directory groups in your organisation.

After your group membership changes, **sign out and back in** so DOrc
picks up the new claims from your token.

See [Roles & Access Control](Roles-%26-Access-Control) for the full
picture.
