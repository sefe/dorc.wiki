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
| POST   | `/RefDataProjects`                | `PowerUser` or `Admin`.                                            |
| PUT    | `/RefDataProjects`                | Project **Write**, or `Admin`.                                     |
| DELETE | `/RefDataProjects/{id}`           | `Admin`, or `PowerUser` **and** project **Write**.                 |

There is no separate `/RefData` route in this controller — full
project + component-tree read/write goes through `/RefDataProjects`
and the project model's component list.

## Environments (`/RefDataEnvironments`)

| Method | Endpoint                                    | Privilege required                                                |
| ------ | -------------------------------------------- | ------------------------------------------------------------------ |
| GET    | `/RefDataEnvironments`                      | Any signed-in user.                                                |
| GET    | `/RefDataEnvironments/GetAllEnvironmentNames` | Any signed-in user.                                              |
| GET    | `/RefDataEnvironments/IsEnvironmentOwner`   | Any signed-in user.                                                |
| POST   | `/RefDataEnvironments` (non-prod)           | `PowerUser` or `Admin`.                                            |
| POST   | `/RefDataEnvironments` (production)         | `Admin` only.                                                      |
| PUT    | `/RefDataEnvironments`                      | Environment **Write**, **Owner**, or `Admin`.                      |
| DELETE | `/RefDataEnvironments`                      | Environment **Owner** or `Admin`.                                  |
| POST   | `/RefDataEnvironments/Clone`                | `PowerUser`/`Admin`, or **Owner** of the source environment.       |

## Variable values (`/PropertyValues`)

| Method | Endpoint             | Privilege required                                                          |
| ------ | ---------------------- | ------------------------------------------------------------------------------ |
| GET    | `/PropertyValues/...` | Any signed-in user for non-secret values. Secure values you lack **Read Secrets** for come back blank; if *every* value in the response would be secure and you lack Read Secrets, the call is rejected with `403` rather than returning an all-blank result. |
| POST   | `/PropertyValues`     | Environment **Write**, **Owner**, or `Admin` for the target scope.             |
| PUT    | `/PropertyValues`     | Environment **Write**, **Owner**, or `Admin` for the target scope.             |
| DELETE | `/PropertyValues`     | Environment **Write**, **Owner**, or `Admin` for the target scope.             |

## Variable definitions (`/Properties`, `/RefDataProperties`)

| Method | Endpoint             | Privilege required                                                |
| ------ | ---------------------- | ------------------------------------------------------------------- |
| GET    | `/Properties`         | Any signed-in user.                                                |
| GET    | `/Properties/id={id}` | Any signed-in user.                                                |
| POST   | `/Properties`         | `PowerUser` or `Admin`.                                            |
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
| PUT    | `/AccessControl` (environment) | Environment **Write**, **Owner**, or `Admin`. Owner is an independent route to this right, not an extra requirement on top of Write. |
| PUT    | `/AccessControl` (project)     | Project **Write** or `Admin`. Project **Owner** alone is **not** sufficient.                             |
| PUT    | `/AccessControl` (granting Read Secrets, environment) | Caller must already hold **Read Secrets**, **Owner**, or `Admin` on that environment.        |
| PUT    | `/AccessControl` (granting Read Secrets, project)     | Caller must be that project's **Owner**, or `Admin`. Project **Write** alone is **not** sufficient to grant Read Secrets. |

Owner-count enforcement (cannot drop to zero owners, cannot exceed two)
applies **only to environments** — there is no equivalent cap enforced
for project owners.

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
| PUT    | `/MakeLikeProd` (run a bundle)            | Target environment **Owner** or `Admin`. Rejected outright if the target environment is flagged production, regardless of privilege. |
| GET    | `/BundledRequests`, `/BundledRequests/RequestsForBundle` | Any signed-in user.                                  |
| POST   | `/BundledRequests` (add a step)          | Owning project **Write**.                                          |
| PUT    | `/BundledRequests` (edit a step)         | Owning project **Write**.                                          |
| DELETE | `/BundledRequests` (delete a step)       | Owning project **Write** — looked up from the step's project, not just any signed-in user. |

## Reset app password (`/ResetAppPassword`)

| Method | Endpoint                    | Privilege required                                                                          |
| ------ | ----------------------------- | ------------------------------------------------------------------------------------------------ |
| PUT    | `/ResetAppPassword/ForUser`  | Environment **Write**, **Owner**, or `Admin`, and only succeeds for Endur-enabled environments where the calling user is registered as an app user on that environment. |

## Two cross-cutting rules to remember

1. **Environment Write and Owner are independent routes to the same
   modify rights** (including editing that environment's access list).
   **Project Write and Owner are not equivalent** — Owner alone does
   not let you edit a project or its access list; you need Write.
2. **A grant cannot exceed the granter**, but the specific rule differs
   by resource: on an environment, the granter needs Read Secrets (or
   Owner/Admin) themselves; on a project, the granter needs to be that
   project's Owner (or Admin) — project Write alone is not enough to
   grant Read Secrets.

For the user-friendly version of all of this (with worked scenarios
and the "I want to…" table), see
[Roles & Access Control](Roles-%26-Access-Control).
