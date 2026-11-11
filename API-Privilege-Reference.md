# API Privilege Reference

This page is the endpoint-by-endpoint authorization reference for the
DOrc REST API — what each endpoint requires beyond being signed in.
Generated OpenAPI/Swagger metadata describes request/response shapes
and the OAuth security scheme, but does **not** encode these
per-endpoint authorization rules (they are inline controller checks),
so this page remains the source for that specific question. For
request/response shapes and how to authenticate, see
[REST API Reference](REST-API-Reference) and
[Authentication and API Clients](Authentication-and-API-Clients). For
the conceptual model (roles, privileges, escalation guard), see
[Roles & Access Control](Roles-%26-Access-Control) — read that first,
this page assumes its terminology.

> **Source of truth.** Every row below is read directly from the
> controllers under `src/Dorc.Api/Controllers` on `main`, not from
> generated documentation. If a controller changes, this table can
> drift — treat it as a strong starting point for troubleshooting a
> `403`, and confirm against the controller source for anything
> security-critical.

All endpoints require a signed-in caller (`[Authorize]` at the
controller level); "any signed-in user" below means there is no
additional check beyond that.

## Projects (`/RefDataProjects`, `/RefData`)

| Method | Endpoint                          | Privilege required                                                |
| ------ | --------------------------------- | ------------------------------------------------------------------ |
| GET    | `/RefDataProjects`                | Any signed-in user.                                                |
| GET    | `/RefDataProjects/{name}`         | Any signed-in user.                                                |
| GET    | `/RefDataProjects/ById/{id}`      | Any signed-in user.                                                |
| POST   | `/RefDataProjects`                | `PowerUser` or `Admin` (creator is granted `Owner \| Write`, without `ReadSecrets`). |
| PUT    | `/RefDataProjects`                | Project **Write**, Project **Owner**, or `Admin`.                  |
| DELETE | `/RefDataProjects/{id}`           | `Admin`, or `PowerUser` **and** (Project **Write** or **Owner**).  |

There is no separate `/RefData` route in this controller — full
project + component-tree read/write goes through `/RefDataProjects`
and the project model's component list.

## Environments (`/RefDataEnvironments`)

| Method | Endpoint                                    | Privilege required                                                |
| ------ | -------------------------------------------- | ------------------------------------------------------------------ |
| GET    | `/RefDataEnvironments`                      | Any signed-in user.                                                |
| GET    | `/RefDataEnvironments/GetAllEnvironmentNames` | Any signed-in user.                                              |
| GET    | `/RefDataEnvironments/IsEnvironmentOwner`   | Any signed-in user.                                                |
| POST   | `/RefDataEnvironments` (non-prod)           | `PowerUser` or `Admin` (creator is granted `Owner`, without `ReadSecrets`). |
| POST   | `/RefDataEnvironments` (production)         | `Admin` only.                                                      |
| PUT    | `/RefDataEnvironments`                      | Environment **Write**, **Owner**, or `Admin` (renaming or changing `EnvironmentSecure` requires **Owner** or `Admin`; changing `EnvironmentIsProd` requires `Admin`). |
| DELETE | `/RefDataEnvironments`                      | Environment **Owner** or `Admin` (`Write` alone is rejected with `403`). |
| POST   | `/RefDataEnvironments/Clone`                | `PowerUser`, `Admin`, or source Environment **Owner** (copying infra from a `Prod` source requires `Admin`; `CopyPropertyValues = true` requires explicit `ReadSecrets` on the source environment). |

## Variable values (`/PropertyValues`, `/RefDataScopedPropertyValues`, `/RefDataSearchPropertyValues`)

| Method | Endpoint             | Privilege required                                                          |
| ------ | ---------------------- | ------------------------------------------------------------------------------ |
| GET    | `/PropertyValues/...` | Any signed-in user for non-secret values. Secure values (`Property.Secure = true`) require an **explicit `Read Secrets`** ACL grant (`Allow & 2`, `Deny == 0`) on the target environment (`Read Secrets` is never implied by `Admin`, `PowerUser`, `Owner`, or `Write`); otherwise they are masked (`Value = ""`). Global/unscoped secret values require `HasAccessToAllSecrets`. |
| POST   | `/PropertyValues`     | Environment **Write**, **Owner**, or `Admin` for the target scope (`Admin` for global/unscoped values; `HasAccessToAllSecrets` for global secret values). **Write-without-read supported**: callers with Environment **Write** or **Owner** can set secret variable values (`Property.Secure = true`) without holding `Read Secrets`, and the response masks `Value = ""` unless the caller holds explicit `Read Secrets`. |
| PUT    | `/PropertyValues`     | Environment **Write**, **Owner**, or `Admin` for the target scope (`Admin` for global/unscoped values; `HasAccessToAllSecrets` for global secret values). **Write-without-read supported** (response masks `Value = ""` for secret properties unless caller holds explicit `Read Secrets`). |
| DELETE | `/PropertyValues`     | Environment **Write**, **Owner**, or `Admin` for the target scope (`Admin` for global/unscoped values). |

## Variable definitions (`/Properties`, `/RefDataProperties`)

| Method | Endpoint             | Privilege required                                                |
| ------ | ---------------------- | ------------------------------------------------------------------- |
| GET    | `/Properties`         | Any signed-in user.                                                |
| GET    | `/Properties/id={id}` | Any signed-in user.                                                |
| POST   | `/Properties`, `/Properties/import` | `PowerUser`, `Admin`, or any user with Environment **Write** / **Owner** (`CanModifyEnvironment`) on at least one environment (enables self-service creation of non-secret or secret variable definitions). |
| PUT    | `/Properties`         | `PowerUser` or `Admin`.                                            |
| DELETE | `/Properties`         | `PowerUser` or `Admin`.                                            |
| GET    | `/RefDataProperties`  | Any signed-in user. Read-only — it returns the unified property + value view shown on `/variables`; there is no POST/PUT/DELETE on this controller. |

## Access control (`/AccessControl`)

Access control is replaced atomically with one `PUT`. To add an entry,
include it in the new privilege list; to remove one, omit it.

| Method | Endpoint                     | Privilege required                                                                                    |
| ------ | ------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| GET    | `/AccessControl`             | Any signed-in user who can resolve the object; the response also reports whether *you* can edit it / are an owner / can read secrets. |
| GET    | `/AccessControl/SearchUsers` | Any signed-in user — there is no additional authorization check on this lookup.                        |
| PUT    | `/AccessControl` (environment — `Write`/`Deny` entries) | Environment **Write**, **Owner**, or `Admin`. |
| PUT    | `/AccessControl` (project — `Write`/`Deny` entries)     | Project **Write**, **Owner**, or `Admin`.     |
| PUT    | `/AccessControl` (changing `Owner` bits or deleting `Owner` entries) | Resource **Owner** or `Admin` (`Write` alone cannot grant/revoke `Owner`). |
| PUT    | `/AccessControl` (changing `Read Secrets` bits or deleting `Read Secrets` entries on an environment) | Environment **Owner**, `Admin`, or a user with Environment **Write** who **already holds explicit `Read Secrets`** on that environment (`Write` alone without `Read Secrets` is rejected with `403`). Granting `Read Secrets` on a project is rejected (`403`). |

Minimum owner enforcement (cannot drop to zero owners; no upper cap on
owners) applies **only to environments** — there is no equivalent minimum
enforced for project owners.

## Daemons (`/RefDataDaemons`, `/ServerDaemons`)

| Method | Endpoint                              | Privilege required                                                |
| ------ | -------------------------------------- | ------------------------------------------------------------------- |
| GET    | `/RefDataDaemons`                     | Any signed-in user.                                                |
| POST   | `/RefDataDaemons`                     | `PowerUser` or `Admin`.                                            |
| PUT    | `/RefDataDaemons`                     | `PowerUser` or `Admin`.                                            |
| DELETE | `/RefDataDaemons`                     | `Admin` only.                                                      |
| GET    | `/ServerDaemons/{serverId}`, `/ServerDaemons/by-daemon/{daemonId}` | Any signed-in user.                          |
| POST/DELETE | `/ServerDaemons` (attach/detach) | `PowerUser` or `Admin`.                                            |

## Scripts (`/RefDataScripts`)

The Scripts API only supports list + edit; create and delete are not
exposed. The list endpoint uses `PUT` (it accepts a paged-data operator
body); there is no `GET` on this controller.

| Method | Endpoint                          | Privilege required                                                |
| ------ | ---------------------------------- | ------------------------------------------------------------------- |
| PUT    | `/RefDataScripts`                 | Any signed-in user — paged list, no additional check.              |
| PUT    | `/RefDataScripts/edit`            | `PowerUser` or `Admin`.                                            |

## Bundles (`/MakeLikeProd`, `/BundledRequests`)

The `/MakeLikeProd` endpoint name is historical — the current brand is
"a bundle"; see [Bundles](Bundles).

| Method | Endpoint                                 | Privilege required                                                |
| ------ | ------------------------------------------ | ------------------------------------------------------------------- |
| GET    | `/MakeLikeProd/DataBackups`              | Any signed-in user.                                                |
| GET    | `/MakeLikeProd/NotifyEmailAddress`       | Any signed-in user.                                                |
| PUT    | `/MakeLikeProd` (run a bundle)            | Target environment **Write**, **Owner**, or `Admin`. Rejected outright if the target environment is flagged production, regardless of privilege. |
| GET    | `/BundledRequests`, `/BundledRequests/RequestsForBundle` | Any signed-in user.                                  |
| POST   | `/BundledRequests` (add a step)          | Owning project **Write** or **Owner** (or `Admin`).                |
| PUT    | `/BundledRequests` (edit a step)         | Owning project **Write** or **Owner** (or `Admin`).                |
| DELETE | `/BundledRequests` (delete a step)       | Owning project **Write** or **Owner** (or `Admin`) — looked up from the step's project, not just any signed-in user. |

## Reset app password (`/ResetAppPassword`)

| Method | Endpoint                    | Privilege required                                                                          |
| ------ | ----------------------------- | ------------------------------------------------------------------------------------------------ |
| PUT    | `/ResetAppPassword/ForUser`  | Environment **Write**, **Owner**, or `Admin`, and only succeeds for Endur-enabled environments where the calling user is registered as an app user on that environment. |

## Three cross-cutting rules to remember

1. **Owner is a strict operational superset of Write on both Environments and Projects** (`CanModifyEnvironment` and `CanModifyProject` both accept `Write` or `Owner`, including via AD/Entra group SIDs). However, **only an Owner or Admin can modify `Owner` bits** in `/AccessControl`.
2. **`Read Secrets` is always explicit — never implied.** Neither `Admin`, `PowerUser`, `Owner`, nor `Write` implicitly decrypts `Property.Secure = true` variable values; an explicit `Read Secrets` ACL entry with `Deny == 0` is required.
3. **Privilege escalation guard on `Read Secrets`**: **reading** secret values always requires an explicit `Read Secrets` ACL grant (never implied by `Admin` or `Owner`), while **granting or revoking** `Read Secrets` in `/AccessControl` requires Environment **Owner**, `Admin`, or an existing `Read Secrets` (+ `Write`) holder (`Write` alone cannot self-grant `Read Secrets`).

For the user-friendly version of all of this (with worked scenarios
and the "I want to…" table), see
[Roles & Access Control](Roles-%26-Access-Control).
