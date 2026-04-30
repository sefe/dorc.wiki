# REST API Reference

The DOrc API exposes everything the website does — including the
project / component reference data — over REST. This page is the
quick reference for the bits people most often automate: looking up a
project, editing its component tree, or creating a new project from a
template.

For most users the **DOrc website is the right place** to make these
changes. Use the API when you need bulk edits, scripting, or you want
to keep a project's definition in source control and apply it through
CI.

> For the privilege required by every endpoint in DOrc — not just the
> ones described here — see
> [API Privilege Reference](API-Privilege-Reference).

## Authenticating

All endpoints require a signed-in user. There are two ways to get a
token:

- **Postman / interactive.** Sign in via the same Entra application
  the DOrc website uses, copy the bearer token, and add it to the
  `Authorization: Bearer …` header on your requests.
- **Scripted.** The `DOrc.Cmdlet` PowerShell module accepts a JWT and
  applies it for you. See
  [Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29).

Set `Content-Type: application/json` on every PUT / POST. Some HTTP
clients default to `application/octet-stream`; you'll get an
unhelpful "access denied" if the server can't deserialize the body.

## Find your project's id

The project id is shown on `/projects` in the DOrc website — open the
project's edit dialog, or read it from the URL when you click into a
project. The same id is also returned by `GET /RefDataProjects`.

![image](https://github.com/user-attachments/assets/9b73b18b-ae46-41d7-ba12-eeb3db02b792)
![image](https://github.com/user-attachments/assets/cecaf5f3-6493-417d-996a-0f0c5e15bebc)

## Endpoints at a glance

| Verb     | Endpoint                              | What it does                                                       | Who can call it                                                                  |
| -------- | ------------------------------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------------- |
| `GET`    | `/RefDataProjects`                    | List all projects.                                                 | Any signed-in user.                                                              |
| `GET`    | `/RefDataProjects/{name}`             | One project by name.                                               | Any signed-in user.                                                              |
| `GET`    | `/RefDataProjects/ById/{id}`          | One project by id.                                                 | Any signed-in user.                                                              |
| `GET`    | `/RefData/{id}`                       | Project + full component tree by id.                               | Any signed-in user.                                                              |
| `POST`   | `/RefDataProjects`                    | Create a project (no components).                                  | **PowerUser** or **Admin**.                                                      |
| `PUT`    | `/RefDataProjects`                    | Edit project metadata.                                             | **Write** on the project, or **Admin**.                                          |
| `DELETE` | `/RefDataProjects/{id}`               | Delete a project (rejects if it's still linked to requests).       | **Admin**, or **PowerUser** with **Write** on the project.                       |
| `PUT`    | `/RefData`                            | Replace the project + the entire component tree.                   | **Write** on the project, or **Admin**.                                          |
| `POST`   | `/RefData`                            | Create a new project *and* its component tree in one shot.         | **Admin** only.                                                                  |

All write operations are recorded in the audit table and are visible
on the per-area audit pages — see [Audit & History](Audit-and-History).

## Project metadata model

```json
{
  "ProjectId": 29,
  "ProjectName": "DevOps",
  "ProjectDescription": "Internal DevOps tooling",
  "ArtefactsUrl": "https://dev.azure.com/YourOrg",
  "ArtefactsSubPaths": "Fota;Tooling",
  "ArtefactsBuildRegex": "^MyService\\.main$|^OtherPipeline$",
  "TerraformGitRepoUrl": "https://github.com/your-org/your-tf-repo.git",
  "SourceDatabase": {
    "ServerName": "SQL01",
    "DatabaseName": "AppDB_Prod"
  }
}
```

| Field                  | Meaning                                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------------------ |
| `ProjectId`            | DOrc-assigned id. **Use `0` when creating a new project**, real id when updating.                |
| `ProjectName`          | Unique project name shown in the UI.                                                             |
| `ProjectDescription`   | Free-text description.                                                                           |
| `ArtefactsUrl`         | Azure DevOps organisation / collection URL (or a UNC path for file-based artefacts).             |
| `ArtefactsSubPaths`    | Semicolon-separated list of Azure DevOps project names to scan for build pipelines.              |
| `ArtefactsBuildRegex`  | Regex matched against pipeline names. See [Linking Azure DevOps Builds](Linking-Azure-DevOps-Builds). |
| `TerraformGitRepoUrl`  | Git URL of the Terraform repo for this project (only used by Terraform components).              |
| `SourceDatabase`       | Object with `ServerName` / `DatabaseName` pointing at the production database used to enumerate available data backups when running a bundle. `null` if the project doesn't use bundles. |

## Component tree model

A project's components form a hierarchy. Each component has children;
deployments execute the tree depth-first in the order shown in the UI.

```json
{
  "Project": { "ProjectId": 29, "ProjectName": "DevOps", "...": "..." },
  "Components": [
    {
      "ComponentId": 419,
      "ComponentName": "010 - Restore Database",
      "ScriptPath": "RestoreDatabase.ps1",
      "ParentId": 0,
      "NonProdOnly": true,
      "StopOnFailure": true,
      "IsEnabled": true,
      "PSVersion": "7.4",
      "ComponentType": 0,
      "TerraformSourceType": 0,
      "TerraformGitBranch": null,
      "TerraformSubPath": null,
      "Children": []
    }
  ]
}
```

| Field                  | Meaning                                                                                  |
| ---------------------- | ---------------------------------------------------------------------------------------- |
| `ComponentId`          | DOrc-assigned id. **Use `0` when adding a new component**; real id when editing.         |
| `ComponentName`        | What appears in the deployment tree on `/deploy`.                                        |
| `ScriptPath`           | Path (or JSON path spec) of the script to run for this component.                        |
| `ParentId`             | Id of the parent component, or `0` for top-level.                                        |
| `NonProdOnly`          | `true` to hide the component on production environments.                                 |
| `StopOnFailure`        | `true` to halt the deployment when this component fails.                                 |
| `IsEnabled`            | `false` keeps the component in the tree but skips it.                                    |
| `PSVersion`            | PowerShell version the Runner should use (e.g. `5.1`, `7.4`).                            |
| `ComponentType`        | `0` PowerShell, `1` Terraform.                                                           |
| `TerraformSourceType`  | Terraform-only. `0` shared folder, `1` git repo.                                         |
| `TerraformGitBranch`   | Terraform-only. Branch to check out when `TerraformSourceType` is git.                   |
| `TerraformSubPath`     | Terraform-only. Sub-path within the source where this component's Terraform plan lives.  |
| `Children`             | Array of child components — same model, recursively.                                     |

## Editing the tree (PUT `/RefData`)

- You can edit any field on existing components except their
  `ComponentId`.
- **Add** a new component by inserting it in the tree with
  `ComponentId: 0`. DOrc assigns the real id.
- **Remove** a component by removing the node from the tree. Anything
  below it is removed with it.
- **Move** a component by relocating its node into the `Children`
  array of its new parent.

The whole tree is replaced atomically, so PUT what you want the tree
to look like; don't worry about ordering of insert / update /
delete operations.

## Creating a project (POST `/RefData`)

Send the project + components in one body. `ProjectId` and every
`ComponentId` must be `0`. The caller must hold the **Admin** role.

If you only want to create the project shell (no components), POST to
`/RefDataProjects` instead — that endpoint accepts **PowerUser** as
well.

## Worked example with PowerShell

```powershell
$token = "<JWT_TOKEN>"
$headers = @{
  Authorization  = "Bearer $token"
  "Content-Type" = "application/json"
}

# 1. Read the current state
$project = Invoke-RestMethod -Headers $headers `
    "https://YourDorcPortal/RefData/29"

# 2. Mutate it locally (e.g. add a new component)
$newComponent = [ordered]@{
  ComponentId    = 0
  ComponentName  = "999 - Smoke Tests"
  ScriptPath     = "SmokeTests.ps1"
  ParentId       = 0
  NonProdOnly    = $false
  StopOnFailure  = $false
  IsEnabled      = $true
  PSVersion      = "7.4"
  ComponentType  = 0
  Children       = @()
}
$project.Components += $newComponent

# 3. Send the new state back
Invoke-RestMethod -Method Put -Headers $headers `
    -Body ($project | ConvertTo-Json -Depth 25) `
    "https://YourDorcPortal/RefData"
```

## Auditing

Every write to project metadata or the component tree is recorded in
`dbo.RefDataAudit` and surfaces on `/projects/audit` (and per-project
audit views) in the website. Use the audit page to see who changed what, when, and to
diff the new state against the previous state.

## Security recap

- **Read** is open to any signed-in user.
- **Edit** (`PUT`) requires **Write** on the project (granted via the
  project's access-control dialog), or the **Admin** role.
- **Create** depends on the endpoint: `POST /RefDataProjects` is
  PowerUser-or-Admin, `POST /RefData` is Admin-only.
- **Delete** is Admin, or PowerUser with **Write** on the project.

See [Roles & Access Control](Roles-%26-Access-Control) for the full
picture.
