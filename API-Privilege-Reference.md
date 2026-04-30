# API Privilege Reference

> **Looking for who can do what in DOrc?** The complete user guide is
> [Roles & Access Control](Roles-%26-Access-Control). It covers the
> two roles (`Admin`, `PowerUser`), the per-environment / per-project
> privileges (`Write`, `Read Secrets`, `Owner`), and how to ask for
> access.

This page is the technical companion: what each REST endpoint
checks before allowing the call. Most users never need it. If you're
scripting the DOrc API, working through a `403 Forbidden`, or
auditing access, the table below tells you which privilege the API
expects.

The names in the *Privilege* column map onto the concepts on the
[Roles & Access Control](Roles-%26-Access-Control) page:

| Privilege name in this table   | What it means                                                                       |
| ------------------------------ | ----------------------------------------------------------------------------------- |
| `Admin`                        | The directory-driven `Admin` role. Bypasses every other check.                      |
| `PowerUser`                    | The directory-driven `PowerUser` role.                                              |
| `Project Write`                | The user (or one of their groups) has **Write** on the project's access list.       |
| `Environment Write`            | The user (or one of their groups) has **Write** on the environment's access list.   |
| `Read Secrets (Env)`           | The user (or one of their groups) has **Read Secrets** on the environment.          |
| `Owner (Env)`                  | The user (or one of their groups) has **Owner** on the environment's access list.   |
| `(any)`                        | Any signed-in user.                                                                 |

## Endpoint quick reference

The list below is the high-traffic endpoints — the ones surfaced from
the website and the DOrc PowerShell module. Every endpoint requires a
signed-in user; "any" in the *Privilege* column means there is no
additional check beyond authentication.

### Projects (`/RefDataProjects`, `/RefData`)

| Method | Endpoint                          | Privilege required                                                |
| ------ | --------------------------------- | ----------------------------------------------------------------- |
| GET    | `/RefDataProjects`                | (any)                                                             |
| GET    | `/RefDataProjects/{name}`         | (any)                                                             |
| GET    | `/RefDataProjects/ById/{id}`      | (any)                                                             |
| GET    | `/RefData/{id}`                   | (any)                                                             |
| POST   | `/RefDataProjects`                | `PowerUser` or `Admin`                                            |
| PUT    | `/RefDataProjects`                | `Project Write` or `Admin`                                        |
| DELETE | `/RefDataProjects/{id}`           | `Admin`, or (`PowerUser` and `Project Write`)                     |
| POST   | `/RefData`                        | `Admin` only                                                      |
| PUT    | `/RefData`                        | `Project Write` or `Admin`                                        |

### Environments (`/RefDataEnvironments`)

| Method | Endpoint                                    | Privilege required                                                |
| ------ | ------------------------------------------- | ----------------------------------------------------------------- |
| GET    | `/RefDataEnvironments`                      | (any)                                                             |
| POST   | `/RefDataEnvironments` (non-prod)           | `PowerUser` or `Admin`                                            |
| POST   | `/RefDataEnvironments` (production)         | `Admin` only                                                      |
| PUT    | `/RefDataEnvironments`                      | `Environment Write` or `Admin`                                    |
| DELETE | `/RefDataEnvironments` (body: full env)     | `Owner (Env)` or `Admin`                                          |

### Variable values (`/PropertyValues`)

| Method | Endpoint                          | Privilege required                                                |
| ------ | --------------------------------- | ----------------------------------------------------------------- |
| GET    | `/PropertyValues/...`             | (any) for non-secret; `Read Secrets (Env)` to see secret values   |
| POST   | `/PropertyValues`                 | `Environment Write` (and `Read Secrets` for secret variables)     |
| PUT    | `/PropertyValues`                 | `Environment Write` (and `Read Secrets` for secret variables)     |
| DELETE | `/PropertyValues`                 | `Environment Write`                                               |

### Variable definitions (`/Properties`)

These are the variable *definitions* — name, secure flag, array flag —
shared globally. Per-environment values live on `/PropertyValues`
above.

| Method | Endpoint                          | Privilege required                                                |
| ------ | --------------------------------- | ----------------------------------------------------------------- |
| GET    | `/Properties`                     | (any)                                                             |
| GET    | `/Properties/id={id}`             | (any)                                                             |
| POST   | `/Properties`                     | `PowerUser` or `Admin`                                            |
| PUT    | `/Properties`                     | `PowerUser` or `Admin`                                            |
| DELETE | `/Properties`                     | `PowerUser` or `Admin`                                            |

> `/RefDataProperties` exists too, but it is **read-only** — it returns
> the unified property + value view shown on `/variables`. All writes
> use `/Properties`.

### Access control (`/AccessControl`)

Access control is replaced atomically with one PUT. To add an entry,
include it in the new privilege list. To remove one, omit it. There
is no separate POST or DELETE.

| Method | Endpoint                          | Privilege required                                                |
| ------ | --------------------------------- | ----------------------------------------------------------------- |
| GET    | `/AccessControl`                  | (any)                                                             |
| GET    | `/AccessControl/SearchUsers`      | (any)                                                             |
| PUT    | `/AccessControl`                  | For environments: `Environment Write`, `Owner (Env)`, or `Admin`. For projects: `Project Write` or `Admin` (the Owner privilege alone does **not** grant edit-access-control on a project — Write is required). Granting `Read Secrets` additionally requires that the caller already holds it. Refuses to drop the environment from a non-zero owner count to zero, or to leave more than two owners. |

### Daemons (`/RefDataDaemons`, `/ServerDaemons`)

| Method      | Endpoint                              | Privilege required                                                |
| ----------- | ------------------------------------- | ----------------------------------------------------------------- |
| GET         | `/RefDataDaemons`                     | (any)                                                             |
| POST        | `/RefDataDaemons`                     | `PowerUser` or `Admin`                                            |
| PUT         | `/RefDataDaemons`                     | `PowerUser` or `Admin`                                            |
| DELETE      | `/RefDataDaemons/{id}`                | `Admin` only                                                      |
| POST/DELETE | `/ServerDaemons` (attach/detach)      | `PowerUser` or `Admin`                                            |

### Scripts (`/RefDataScripts`)

The Scripts API only supports list + edit; create and delete are not
exposed. The list endpoint uses PUT (it accepts a paged-data
operator body) — there is no GET on this controller.

| Method | Endpoint                          | Privilege required                                                |
| ------ | --------------------------------- | ----------------------------------------------------------------- |
| PUT    | `/RefDataScripts`                 | (any) — paged list                                                |
| PUT    | `/RefDataScripts/edit`            | `PowerUser` or `Admin`                                            |

### Running a bundle (`/MakeLikeProd`)

The endpoint name is historical — the current brand is "running a
bundle".

| Method | Endpoint                          | Privilege required                                                |
| ------ | --------------------------------- | ----------------------------------------------------------------- |
| GET    | `/MakeLikeProd/DataBackups`       | (any)                                                             |
| GET    | `/MakeLikeProd/NotifyEmailAddress`| (any)                                                             |
| PUT    | `/MakeLikeProd`                   | `Owner (Env)` or `Admin`. Refuses if the target is a production environment. |

### Reset App Password (`/ResetAppPassword`)

| Method | Endpoint                          | Privilege required                                                |
| ------ | --------------------------------- | ----------------------------------------------------------------- |
| PUT    | `/ResetAppPassword`               | (any) — but only succeeds for Endur environments and only if the calling user is registered as an app user on the environment. |

## Two cross-cutting rules to remember

1. **A grant cannot exceed the granter.** If the calling user does
   not hold `Read Secrets` on an environment, they cannot grant
   `Read Secrets` to anyone else. The API returns 403.
2. **The last environment Owner cannot be removed.** Add the new
   Owner first, then remove the old one. There is also a hard cap of
   two Owners per environment.

For the user-friendly version of all of this (with worked scenarios
and the "I want to…" table), see
[Roles & Access Control](Roles-%26-Access-Control).
