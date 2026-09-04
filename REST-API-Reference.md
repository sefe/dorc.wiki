# REST API Reference

The DOrc API exposes everything the website does — including project
and component reference data — over REST. This page is a getting-started
guide for automating DOrc; for most users the **DOrc website is the
right place** to make changes. The **generated OpenAPI/Swagger
document is the authoritative contract for request/response shapes**,
but it does not encode per-endpoint authorization rules (those are
inline controller checks) — for "what privilege does this endpoint
need", see [API Privilege Reference](API-Privilege-Reference) instead.

> **Source of truth.** Request/response shapes are generated from the
> API's OpenAPI document — use Swagger UI (or the raw OpenAPI document)
> for the current, generated contract. Authorization requirements are
> tracked separately on
> [API Privilege Reference](API-Privilege-Reference), read directly
> from controller source. See
> [Authentication and API Clients](Authentication-and-API-Clients) for
> how to reach Swagger and authenticate.

Use the API when you need bulk edits, scripting, or want to keep a
project's definition under source control and apply it through CI —
see [PowerShell and CLI Tools](PowerShell-and-CLI-Tools) for the
module and CLI tools built on top of it.

## Authenticating

All endpoints require a signed-in caller. See
[Authentication and API Clients](Authentication-and-API-Clients) for
the recommended OAuth flows (interactive PKCE for people, client
credentials for services) and how to obtain a token. Set
`Content-Type: application/json` on every PUT/POST — some HTTP clients
default to `application/octet-stream`, which produces a confusing
"access denied" if the server can't deserialize the body.

## Endpoint groups

The table below is an index of the endpoint groups you'll use most
often when automating DOrc, not a complete list — confirm exact paths
and request/response shapes against Swagger, and confirm the privilege
each endpoint requires against
[API Privilege Reference](API-Privilege-Reference).

| Area                       | Endpoint group           | Covers                                                        |
| ---------------------------- | --------------------------- | ------------------------------------------------------------------ |
| Projects & components       | `/RefDataProjects`, `/RefData` | Project metadata and the component tree. See [Projects and Components](Projects-and-Components). |
| Environments                | `/RefDataEnvironments`      | Environment metadata, servers, databases.                          |
| Variable values             | `/PropertyValues`           | Per-environment variable values. See [Variables and Properties](Variables-and-Properties). |
| Variable definitions        | `/Properties`                | Shared variable definitions (name, secure flag, array flag).      |
| Access control              | `/AccessControl`             | Per-resource privilege grants. See [Roles & Access Control](Roles-%26-Access-Control). |
| Daemons                     | `/RefDataDaemons`, `/ServerDaemons` | Daemon definitions and server attachments. See [Daemons](Daemons). |
| Bundles                     | `/MakeLikeProd`              | Running a bundle. The endpoint name is historical; see [Bundles](Bundles). |

Most write operations are recorded in audit tables and visible on the
corresponding audit pages, but not all of them — see
[Audit & History](Audit-and-History) for the specific, current
exclusions (for example, bundle-step changes and project-level access
control changes are not currently audited).

## Finding your project's id

The project id is shown on `/projects` in the DOrc website — open the
project's edit dialog, or read it from the URL when you click into a
project. `GET /RefDataProjects` also returns it.

## Editing a project's component tree, conceptually

The component tree is replaced atomically with a single `PUT` — send
the whole tree as you want it to end up, not a diff:

- **Add** a component by including it with an id of `0`; DOrc assigns
  the real id.
- **Remove** a component by omitting its node (and everything nested
  under it).
- **Move** a component by relocating its node under a different
  parent.

See [Projects and Components](Projects-and-Components) for the
concepts (component fields, PowerShell vs Terraform components) and
Swagger for the exact request/response shape.

## Worked example (fictional values)

```powershell
$authScheme = "Bearer"
$token = "<oauth-access-token>"
$headers = @{
  Authorization  = "$authScheme $token"
  "Content-Type" = "application/json"
}

# 1. Read the current state.
$project = Invoke-RestMethod -Headers $headers `
    "https://dorc.example.com/RefData/29"

# 2. Mutate it locally (e.g. add a new component).
$newComponent = [ordered]@{
  ComponentId    = 0
  ComponentName  = "999 - Smoke Tests"
  ScriptPath     = "SmokeTests.ps1"
  ParentId       = 0
  IsEnabled      = $true
  Children       = @()
}
$project.Components += $newComponent

# 3. Send the new state back.
Invoke-RestMethod -Method Put -Headers $headers `
    -Body ($project | ConvertTo-Json -Depth 25) `
    "https://dorc.example.com/RefData"
```

Replace `dorc.example.com`, the project id, and the token with your
own instance's values.

## Security recap

- **Read** is open to any signed-in user across almost all endpoints.
- **Write/create/delete** checks follow the roles and per-resource
  privileges described in
  [Roles & Access Control](Roles-%26-Access-Control) — for the exact
  privilege a specific endpoint requires, see
  [API Privilege Reference](API-Privilege-Reference), which is kept
  aligned with the controller source (Swagger does not encode this).

## Related

- [Authentication and API Clients](Authentication-and-API-Clients)
- [API Privilege Reference](API-Privilege-Reference)
- [Projects and Components](Projects-and-Components)
- [Roles & Access Control](Roles-%26-Access-Control)
- [PowerShell and CLI Tools](PowerShell-and-CLI-Tools)
