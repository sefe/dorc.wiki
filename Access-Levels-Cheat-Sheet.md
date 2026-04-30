# Access Levels Cheat-Sheet

A compact, page-by-page summary of what an **Admin**, a **PowerUser**,
and a **standard user** can do in DOrc.

> **The full guide** — including the per-resource access list, the
> environment-owner rules and "I want to…" scenarios — is on
> [Roles & Access Control](Roles-%26-Access-Control). This page is
> just the cheat-sheet.

## Roles in one line

- **Admin** — platform operators. Bypass every check.
- **PowerUser** — release engineers / senior engineers, granted by
  directory group. Can create things and edit shared reference data.
- **(no role)** — every other signed-in user. Can read everything;
  needs explicit per-resource grants to change anything.

## Page-by-page

| Area               | Admin                     | PowerUser                                                | (no role) standard user                                                                |
| ------------------ | ------------------------- | -------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **Deploy**         | To any environment.       | To any environment they have **Write** on.               | To any environment they have **Write** on.                                              |
| **Monitor Requests** | View any.                | View any.                                                | View any.                                                                              |
| **Projects**       | Create / edit / delete any. | Create new projects. Edit / delete only with **Write** on the project. | Cannot create. Edit only with **Write** on the project.                              |
| **Environments**   | Create / edit / delete any (incl. production). | Create non-prod. Edit only those with **Write**. | Cannot create. Edit only those with **Write**.                                         |
| **Servers**        | Manage any.               | Add servers; edit only environments they have **Write** on. | Cannot create. Edit only via environments they have **Write** on.                  |
| **Databases**      | Manage any.               | Create / edit any.                                       | Create / edit any. Deleting an attached database is blocked (`409`); delete only succeeds once the database has been detached from every environment. |
| **Variables (definitions)** | Create / edit / delete any. | Create / edit / delete any.                       | Cannot create or edit definitions.                                                     |
| **Variable values (per env)** | Set on any env.    | Set on environments they have **Write** on.              | Set on environments they have **Write** on.                                            |
| **Secret values**  | Read on any env.          | Read on environments they have **Read Secrets** on.       | Read on environments they have **Read Secrets** on.                                    |
| **Scripts**        | Edit any.                 | Edit any (scripts are shared reference data).             | Cannot edit.                                                                           |
| **Daemons**        | Create / attach / detach. | Create / attach / detach.                                | Cannot create / attach / detach.                                                       |
| **Permissions** (used in deployment-request access flows) | Create / edit / delete. | Create only. | Cannot.                                |
| **Audit**          | Read any.                 | Read any.                                                | Read any.                                                                              |
| **About**          | View.                     | View.                                                    | View.                                                                                  |
| **Access control on a resource** | Manage any. | Manage only resources they own. The privilege-escalation guard still applies (you can't grant `Read Secrets` you don't have). | Manage only resources they own. Same guard. |

## A few rules that catch people out

- **Read access is universal.** Anyone signed-in can browse every
  project and every environment, including the deployment history.
  There's no concept of "private" data.
- **PowerUser ≠ blanket Write.** Creating reference data does not give
  PowerUsers the right to edit any project / environment they didn't
  create. The per-resource access list still applies.
- **Production environments are Admin-only to create.** PowerUsers
  can create non-production environments only.
- **Environments must have an owner — and at most two.** You cannot
  remove the last Owner; add the new one first.
- **Read Secrets cannot be granted by someone who doesn't have it.**
  DOrc rejects the change with an error.

## Where to ask for access

- For a specific environment: an existing **Owner**, or an **Admin**.
- For a specific project: a user who holds the project's **Owner**
  privilege, or an **Admin**.
- For role membership (PowerUser, Admin): whoever administers the
  DOrc directory groups in your organisation.

After your group membership changes, **sign out and back in** so DOrc
picks up the new claims from your token.
