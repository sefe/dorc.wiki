# Feature RACI & Object Protection Matrix

This page is the authoritative, end-to-end **RACI and Object Protection reference** for every feature in DOrc. It maps:

1. **Global Directory Roles** (`Admin`, `PowerUser`, `Standard User`)
2. **Per-Object ACL Privileges** (`Environment Owner`, `Environment Write`, `Environment ReadSecrets`, `Project Owner`, `Project Write`, `Project ReadSecrets`, and `Deny`)
3. **Object-Level Protections & Guardrails** (`EnvironmentIsProd`, `Property.Secure`, Shared-Resource multi-environment locks, Disabled Components, and Terraform 4-Eyes Approval)

For narrative guidance and common user scenarios, see [Roles & Access Control](Roles-%26-Access-Control). For a single-page summary, see [Access Levels Cheat-Sheet](Access-Levels-Cheat-Sheet). For controller-by-controller HTTP endpoints, see [API Privilege Reference](API-Privilege-Reference).

---

## 1. Legend & RACI Definitions

In DOrc's authorization model, actions are governed by a combination of **Directory Role** (from Entra ID / Active Directory claims) and **Per-Object ACL** (stored per Environment or Project in the `AccessControl` table):

| Code | Meaning in DOrc |
| :--- | :--- |
| **A (Accountable / Approver)** | Owns the resource or platform governance (`Admin` globally; `Environment Owner` / `Project Owner` on a specific object). |
| **R (Responsible / Permitted)** | Can execute the action in the UI and REST API. |
| **C (Consulted / Conditional)** | Permitted **only** when combined with a specific object ACL or when an object protection condition is met (see the **Object Protection & Conditions** column). |
| **I (Informed / Read-Only)** | Can view the resource, status, logs, or audit trail, but cannot execute or mutate it. |
| **— (Denied)** | Blocked by UI state and/or HTTP `403 Forbidden`. |

---

## 2. Actor & Privilege Hierarchy

### 2.1 Global Directory Roles
| Role | Source | Summary of Authority |
| :--- | :--- | :--- |
| **Admin** | Directory group (`Admin` claim) | Full platform superuser. Bypasses all per-environment and per-project ACL checks (`SecurityObjectFilter.HasPrivilege` returns `true` for `Admin`). Subject only to hard safety guardrails (e.g. cannot run a Bundle Request against a Production environment; cannot self-approve a Production Terraform plan). |
| **PowerUser** | Directory group (`PowerUser` claim) | Can create new projects, non-production environments, variable definitions (`Properties`), daemon definitions, permission definitions, and unmapped shared resources, and can edit shared scripts and daemons. **Does not** bypass per-environment or per-project `Write` / `Owner` / `ReadSecrets` ACLs on existing resources. |
| **Standard User** | Any authenticated DOrc user | Universal **Read** access across projects, environments, deployments, non-secret variables, and audit history. Must hold explicit per-environment or per-project ACL grants (`Write`, `Owner`, `ReadSecrets`) to deploy or modify resources. |

### 2.2 Per-Object Access Control List (ACL) Bitmask
Each **Environment** and **Project** is a `SecurityObject` with ACL entries matched against the caller's user SID/PID and directory group SIDs:

| Bit / Flag | Value | On an **Environment** | On a **Project** |
| :--- | :---: | :--- | :--- |
| **Write** | `1` (`0x01`) | Grants `CanModifyEnvironment`: deploy builds, edit environment details, attach/detach servers/DBs/tenants, manage daemons, set variable values, and edit the environment's Access Control list. | Grants `CanModifyProject`: edit project metadata, component tree, deployment definitions, environment mappings, bundle steps, and the project's Access Control list. |
| **ReadSecrets** | `2` (`0x02`) | Grants `CanReadSecrets`: decrypt and view `Secure` variable values scoped to the environment, and grant `ReadSecrets` to other principals on that environment. | Stored in the project ACL; note that granting `ReadSecrets` on a project is gated by **Project Owner** or **Admin**. |
| **Owner** | `4` (`0x04`) | **Independent path to full environment control**: grants `CanModifyEnvironment` + `CanReadSecrets` + **Owner-exclusive actions** (Delete Environment, Clone Environment as non-PowerUser, Queue Bundle Request / Make Like Prod, Update Environment Owner, Reset SQL Password on behalf). Enforced **1–2 Owner cap**. | Grants `IsProjectOwnerOrAdmin`: required (unless `Admin`) to grant `ReadSecrets` on the project and to manage Terraform backend cutovers/unlocks. **Does not** by itself grant `CanModifyProject` (`Project Write` is still required to edit the project or its ACL). |
| **Deny** | Any bit `> 0` | **Explicit Deny**: if any matching ACL entry for the user/group has `Deny > 0`, `HasPrivilege` returns `false` for all non-Admin users, overriding any `Allow` bits from other groups. | Same as Environment — any `Deny > 0` overrides `Allow` bits for non-Admin users. |

---

## 3. Object-Level Protections & Hard Guardrails

Even when a user holds a role or ACL privilege, DOrc enforces the following **Object Protections** on the target resource:

| Object Protection / Flag | Where Set | What It Protects & Enforces |
| :--- | :--- | :--- |
| **`EnvironmentIsProd = true`** (Production Environment) | Environment creation (`RefDataEnvironments`) | 1. **Creation**: Only `Admin` can create an environment with `EnvironmentIsProd = true` (`PowerUser` is rejected with `403`).<br>2. **Immutable**: Cannot be toggled after creation.<br>3. **Bundle Requests Blocked**: `/MakeLikeProd` (`PUT`) refuses to run against any `EnvironmentIsProd = true` target (`403 Forbidden`), even for `Admin` and `Environment Owner`.<br>4. **SQL Password Reset Disabled**: `Reset SQL Account Password for...` is disabled in the UI for production environments.<br>5. **Terraform 4-Eyes Approval**: By default, production environments require a **separate approver** for Terraform plans — the submitter cannot approve their own plan, even if they are `Admin`.<br>6. **Runner Identity**: Uses production deployment credentials. |
| **`Property.Secure = true`** (Secret Variable) | Variable definition (`/variables` / `Properties`) | 1. **Definition Flag**: Only `PowerUser` or `Admin` can create a property or toggle `Secure`.<br>2. **Encrypted at Rest**: Values are encrypted via `IPropertyEncryptor`.<br>3. **Read Masking**: Users without `Environment ReadSecrets`, `Environment Owner`, or `Admin` receive blank values (or `403` when querying only secret values).<br>4. **Privilege Escalation Guard**: A user with `Environment Write` (or `Project Write`) **cannot** grant `ReadSecrets` to themselves or others unless they already hold `ReadSecrets`/`Owner` on that environment (or `Project Owner` on that project, or `Admin`). |
| **Environment Owner Count (`1..2`)** | Environment ACL (`/AccessControl` & `RefDataEnvironments`) | Every environment must have **at least 1** and **at most 2** principals with the `Owner` (`Allow = 4`) bit. Saving an ACL with `0` or `>2` owners is rejected with `400 Bad Request`. (Projects do not have an owner count cap.) |
| **Shared Infrastructure Multi-Environment Lock** | `Servers`, `Databases`, `Containers`, `Cloud Resources`, `API Registrations` | Infrastructure records can be mapped to multiple environments.<br>• **Attach / Detach** to environment $E$: requires `Write` or `Owner` on $E$ (or `Admin`).<br>• **Edit or Delete** the shared record itself: requires `Write` or `Owner` on **every environment currently attached to that record** (or `Admin`). If the record is attached to `DEV01` and `UAT01` and you only have `Write` on `DEV01`, editing or deleting the server/DB/container is blocked with `403 Forbidden`.<br>• **Unmapped records** (attached to 0 environments): `Containers`, `Cloud Resources`, and `API Registrations` require `PowerUser` or `Admin` to create/edit/delete; unattached `Servers` and `Databases` can be created by any signed-in user. |
| **`Component.IsEnabled = false`** (Disabled Component) | Project Component Tree (`RefDataProjects`) | 1. **Deploy UI**: Checkbox is disabled and badged `Disabled`; cannot be selected directly, via parent container cascade, via build bundle (`bundle.json`), or via URL `componentId` preselection.<br>2. **Container Inheritance**: Disabling a parent container component automatically disables all of its descendant components.<br>3. **API Guard**: `POST /Request` rejects any deployment request containing a disabled component (`400 Bad Request`). |
| **Shared Component Lock (`Projects.Count > 1`)** | Component linked to $>1$ Project | `DeploymentDefinitions` marks components shared across multiple projects as `CanEdit = false` so editing one project's definition does not silently mutate another project. |
| **Terraform Separate Approver (`RequireSeparateApprover`)** | `TerraformController` (`Confirm`) | When enabled globally or on `EnvironmentIsProd = true` environments, the user who submitted the deployment request (`Submitter`) is forbidden (`403`) from confirming/approving the generated Terraform plan (`DOMAIN\user` and `user@domain` canonicalised to the same principal). |
| **`ConfigValue.IsSecured` / `IsForProd`** | `/config-values` (`ConfigValues` / `RefDataConfig`) | Platform configuration values are readable by signed-in users (with secured values masked), but creating, editing, or deleting configuration values is strictly **`Admin`-only**. |

---

## 4. Comprehensive Feature RACI Matrix

### 4.1 Deployments, Bundles & Runtime Monitoring

| Feature / Action | UI Location / API Endpoint | Admin | PowerUser (no ACL) | Standard User (no ACL) | Env `Write` | Env `Owner` | Env `ReadSecrets` | Project `Write` | Project `Owner` | Object Protection & Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Browse projects, environments, builds & request monitor** | `/deploy`, `/monitor-requests`, `GET /RequestStatuses` | **A/R** | **I** | **I** | **I** | **I** | **I** | **I** | **I** | Open to all signed-in users. |
| **Queue a deployment (PowerShell or Terraform)** | `/deploy`, `POST /Request` | **A/R** | — | — | **R** | **R** | — | **R** *(1)* | — | *(1)* `RequestService` allows `CanModifyProject` **or** `CanModifyEnvironment` (`Env Write` / `Env Owner` / `Admin`). Disabled components (`IsEnabled = false`) are rejected (`400`). |
| **Cancel / Pause / Resume a pending or running deployment** | `/monitor-requests`, `/monitor-result`, `PUT /Request/cancel\|pause\|resume` | **A/R** | — | — | **R** | **R** | — | **R** *(1)* | — | Requires modify rights on the request's project or target environment (`UserEditable` on the request row). |
| **Restart a completed/failed deployment** | `/monitor-requests`, `/monitor-result`, `POST /Request/restart` | **A/R** | — | — | **R** | **R** | — | **R** *(1)* | — | Requires modify rights on the request's project or target environment. |
| **Copy Environment Builds (`CopyEnvBuild`)** | `PUT /CopyEnvBuild/*` | **A/R** | — | — | **R** | **R** | — | — | — | Requires `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`) on the **target** environment. |
| **Queue a Bundle Request (Make Like Prod)** | Environment Control Center → `Bundle Request...`, `PUT /MakeLikeProd` | **A/R** *(2)* | — | — | — *(3)* | **R** *(2)* | — | — | — | *(2)* **Blocked (`403`) if `EnvironmentIsProd = true`**, even for `Admin`/`Env Owner`.<br>*(3)* **Requires `Env Owner` or `Admin`** — `Env Write` alone is rejected with `403`. |
| **View Terraform plan & diff** | `/monitor-result`, `GET /Terraform/plan/{id}` | **A/R** | — | — | **R** | **R** | — | — | — | Requires `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`) on the request's target environment. |
| **Approve / Confirm a Terraform plan** | `/monitor-result`, `POST /Terraform/plan/{id}/confirm` | **A/R** *(4)* | — | — | **R** *(4)* | **R** *(4)* | — | — | — | *(4)* **4-Eyes Protection**: on `EnvironmentIsProd = true` (or when configured), the request submitter **cannot** approve their own plan (`403`), even if `Admin`. |
| **Discard / Reject a Terraform plan** | `/monitor-result`, `POST /Terraform/plan/{id}/discard` | **A/R** | — | — | **R** | **R** | — | — | — | Requires `CanModifyEnvironment` on the target environment (submitter *may* discard their own plan). |

---

### 4.2 Environments & Environment Control Center

| Feature / Action | UI Location / API Endpoint | Admin | PowerUser (no ACL) | Standard User (no ACL) | Env `Write` | Env `Owner` | Env `ReadSecrets` | Object Protection & Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **View environment metadata, history, servers, DBs, daemons, tenants, components** | `/environments`, `/environment/{name}/*`, `GET /RefDataEnvironments*` | **A/R** | **I** | **I** | **I** | **I** | **I** | Open to all signed-in users. |
| **Create a Non-Production environment (`EnvironmentIsProd = false`)** | `/environments`, `POST /RefDataEnvironments` | **A/R** | **R** | — | — | — | — | Requires `PowerUser` or `Admin`. Creator is set as initial `Owner`. |
| **Create a Production environment (`EnvironmentIsProd = true`)** | `/environments`, `POST /RefDataEnvironments` | **A/R** | — | — | — | — | — | **`Admin` only.** `PowerUser` is rejected with `403`. |
| **Edit environment details (Description, FileShare, ThinClient, Notes, etc.)** | `/environment/{name}/metadata`, `PUT /RefDataEnvironments` | **A/R** | — | — | **R** | **R** | — | Requires `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`). |
| **Set or detach Parent Environment (variable inheritance hierarchy)** | `/environment/{name}/metadata`, `PUT /RefDataEnvironmentsDetails/SetParentForEnvironment` | **A/R** | — | — | **R** | **R** | — | Requires `CanModifyEnvironment` on the **child** environment. |
| **Clone an environment** | `/environments`, `POST /RefDataEnvironments/Clone` | **A/R** | **R** *(5)* | — | — | **R** *(5)* | — | *(5)* Allowed for `Admin`, `PowerUser` (any source env), or `Env Owner` of the source environment (`Env Write` alone cannot clone). |
| **Delete an environment** | Environment Control Center → `Delete Environment...`, `DELETE /RefDataEnvironments` | **A/R** | — | — | — | **R** | — | **Requires `Env Owner` or `Admin`.** `Env Write` alone cannot delete an environment. |
| **Update environment owner directly (`owner/{id}`)** | `PUT /RefDataEnvironmentsUsers/owner/{id}` | **A/R** | — | — | — | **R** | — | Requires `Env Owner` or `Admin`. (Note: owners can also be changed via `PUT /AccessControl` by `Env Write`, `Env Owner`, or `Admin`.) |
| **Reset SQL Account Password on behalf of an App User** | Environment Control Center → `Reset SQL Account Password for...`, `PUT /ResetAppPassword/ForUser` | **A/R** *(6)* | — | — | **C** *(6)* | **R** *(6)* | — | *(6)* Endur environments only. UI button requires `Env Owner` or `Admin` **and** `EnvironmentIsProd = false`. Self-service endpoint (`/ResetAppPassword/ForUser`) checks `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`). |

---

### 4.3 Projects, Component Trees, Bundles & Terraform Backends

| Feature / Action | UI Location / API Endpoint | Admin | PowerUser (no ACL) | Standard User (no ACL) | Project `Write` | Project `Owner` | Project `ReadSecrets` | Object Protection & Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Browse projects, component trees, deployment definitions & history** | `/projects`, `/deployment-definitions`, `GET /RefDataProjects*` | **A/R** | **I** | **I** | **I** | **I** | **I** | Open to all signed-in users. (`DeploymentDefinitions` scopes to projects where user has `Project Write` or accessible mapped environments.) |
| **Create a new project** | `/projects`, `POST /RefDataProjects` | **A/R** | **R** | — | — | — | — | Requires `PowerUser` or `Admin`. Creator is automatically granted `Project Write` + `Project ReadSecrets` on the new project. |
| **Edit project metadata, ADO build regex, or component tree** | `/project-ref-data`, `/deployment-definitions`, `PUT /RefDataProjects`, `POST /RefData` | **A/R** | — *(7)* | — | **R** | — *(8)* | — | *(7)* `PowerUser` without `Project Write` cannot edit an existing project.<br>*(8)* `Project Owner` alone does **not** grant `CanModifyProject`; `Project Write` (or `Admin`) is required.<br>• Shared components (`Projects.Count > 1`) are locked (`CanEdit = false`). |
| **Delete a project** | `/projects`, `DELETE /RefDataProjects/{id}`, `DELETE /RefData` | **A/R** | **C** *(9)* | — | **C** *(9)* | — | — | *(9)* `DELETE /RefDataProjects/{id}` allows `Admin` **or** (`PowerUser` **and** `Project Write`). `DELETE /RefData` is `Admin`-only. |
| **Map / unmap environments to a project** | `/project-envs`, `POST / DELETE /RefDataProjectEnvironmentMappings` | **A/R** | — | — | **R** | — | — | Requires `CanModifyProject` (`Project Write` or `Admin`). |
| **Create / edit / delete Bundle steps on a project** | `/project-envs/{id}/bundles`, `POST / PUT / DELETE /BundledRequests` | **A/R** | — | — | **R** | — | — | Requires `CanModifyProject` (`Project Write` or `Admin`) on the owning project. |
| **Manage Terraform Backend Cutovers & State Unlocks** | `/project-ref-data`, `TerraformController`, `TerraformBackendCutoversController` | **A/R** | — | — | — | **C** *(10)* | — | *(10)* Terraform state unlock / backend operations require `IsProjectOwnerOrAdmin` (`Project Owner` or `Admin`) plus `CanModifyEnvironment` on the target environment; cutover controller endpoints require `Admin`. |

---

### 4.4 Variables (Property Definitions & Scoped Property Values)

| Feature / Action | UI Location / API Endpoint | Admin | PowerUser (no ACL) | Standard User (no ACL) | Env `Write` | Env `Owner` | Env `ReadSecrets` | Object Protection & Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **View variable definitions (`Properties`)** | `/variables`, `GET /Properties`, `GET /RefDataProperties` | **A/R** | **I** | **I** | **I** | **I** | **I** | Open to all signed-in users. |
| **Create / edit / delete a variable definition (`Name`, `Secure`, `IsArray`)** | `/variables`, `POST / PUT / DELETE /Properties` | **A/R** | **R** | — | — | — | — | Requires `PowerUser` or `Admin`. Toggling `Secure` or `IsArray` on a variable definition is a global schema change. |
| **Read non-secret variable values (`Property.Secure = false`)** | `/variables-value-lookup`, `/environment/{name}/variables`, `GET /PropertyValues` | **A/R** | **I** | **I** | **I** | **I** | **I** | Open to all signed-in users. |
| **Read secret variable values (`Property.Secure = true`)** | `/variables-value-lookup`, `/environment/{name}/variables`, `GET /PropertyValues` | **A/R** | — | — | — | **R** | **R** | Requires `CanReadSecrets` (`Env ReadSecrets`, `Env Owner`, or `Admin`) on the scoped environment. Otherwise masked/empty (or `403` if all requested values are secret). |
| **Create / update / delete an environment-scoped variable value** | `/environment/{name}/variables`, `POST / PUT / DELETE /PropertyValues`, `PUT /RefDataScopedPropertyValues` | **A/R** | — | — | **R** | **R** | — | Requires `CanModifyPropertyValue` → `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`) on the target environment. |
| **Create / update / delete a default (unscoped / global) variable value** | `/variables-value-lookup`, `POST / PUT / DELETE /PropertyValues` (`PropertyValueFilter = null`) | **A/R** | **R** *(11)* | — | — | — | — | *(11)* When `PropertyValueFilter` is empty/unscoped, `CanModifyPropertyValue` checks `IsPowerUser` or `IsAdmin`. Editing via `/RefDataSearchPropertyValues` grid requires `Admin` for unscoped rows. |

---

### 4.5 Access Control Lists (`/AccessControl`)

| Feature / Action | UI Location / API Endpoint | Admin | PowerUser (no ACL) | Standard User (no ACL) | Env `Write` | Env `Owner` | Env `ReadSecrets` | Project `Write` | Project `Owner` | Object Protection & Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **View an Environment or Project Access Control list** | `Environment Access...` / `Project Access...`, `GET /AccessControl` | **A/R** | **I** | **I** | **I** | **I** | **I** | **I** | **I** | Any signed-in user can inspect who holds `Write`, `ReadSecrets`, `Owner`, or `Deny`. |
| **Edit an Environment's Access Control list (grant/revoke `Write`, `Owner`, `Deny`)** | `PUT /AccessControl` (`Type = Environment`) | **A/R** | — | — | **R** | **R** | — | — | — | Either `Env Write` **or** `Env Owner` (or `Admin`) can edit the environment ACL, including changing who is `Owner`. Must preserve **1–2 Owners**. |
| **Grant / revoke `ReadSecrets` on an Environment** | `PUT /AccessControl` (`Type = Environment`) | **A/R** | — | — | — *(12)* | **R** | **R** *(12)* | — | — | *(12)* **Privilege Escalation Guard**: caller must have `CanModifyEnvironment` (`Env Write` or `Env Owner`) **AND** `CanReadSecrets` (`Env ReadSecrets` or `Env Owner`), or be `Admin`. `Env Write` alone cannot grant or revoke `ReadSecrets`. |
| **Edit a Project's Access Control list (grant/revoke `Write`, `Owner`, `Deny`)** | `PUT /AccessControl` (`Type = Project`) | **A/R** | — | — | — | — | — | **R** | — *(13)* | *(13)* **Requires `Project Write` or `Admin`.** Holding `Project Owner` without `Project Write` is **not** sufficient to edit the project ACL. |
| **Grant / revoke `ReadSecrets` on a Project** | `PUT /AccessControl` (`Type = Project`) | **A/R** | — | — | — | — | — | — *(14)* | **C** *(14)* | *(14)* **Privilege Escalation Guard**: caller must have `CanModifyProject` (`Project Write`) **AND** `IsProjectOwnerOrAdmin` (`Project Owner`), or be `Admin`. `Project Write` alone cannot grant `ReadSecrets`. |

---

### 4.6 Infrastructure & Shared Resources (Servers, Databases, Daemons, Containers, Cloud, APIs)

| Feature / Action | UI Location / API Endpoint | Admin | PowerUser (no ACL) | Standard User (no ACL) | Env `Write` / `Owner` (Target Env) | Env `Write` / `Owner` (ALL Mapped Envs) | Object Protection & Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Browse Servers, Databases, Daemons, Containers, Cloud Resources, API Registrations** | `/servers`, `/databases`, `/daemons`, `GET /RefData*` | **A/R** | **I** | **I** | **I** | **I** | Open to all signed-in users. |
| **Create a new Server or Database record in the catalogue** | `/servers`, `/databases`, `POST /RefDataServers`, `POST /RefDataDatabases` | **A/R** | **R** | **R** | **R** | **R** | Creating an unattached Server or Database record in the catalogue is open to any signed-in user. |
| **Edit or Delete a Server or Database record** | `/servers`, `/databases`, `PUT / DELETE /RefDataServers`, `PUT / DELETE /RefDataDatabases` | **A/R** | **C** *(15)* | **C** *(15)* | — | **R** *(15)* | *(15)* **Multi-Environment Lock**: caller must hold `CanModifyEnvironment` (`Env Write` or `Env Owner`) on **every environment the Server/DB is attached to** (or be `Admin`). Databases must also be detached from all environments before deletion (`409 Conflict`). |
| **Attach / Detach a Server or Database to/from an Environment** | `/environment/{name}/servers\|databases`, `PUT /RefDataEnvironmentsDetails` | **A/R** | — | — | **R** | — | Requires `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`) on that specific environment. |
| **Manage Database App Users / Permissions on an Environment** | `/environment/{name}/users`, `PUT / POST / DELETE /RefDataUserPermissions` | **A/R** | — | — | **R** | — | Requires `CanModifyEnvironment` on the environment associated with that database. |
| **Create / Edit a Daemon definition (`RefDataDaemons`)** | `/daemons`, `POST / PUT /RefDataDaemons` | **A/R** | **R** | — | — | — | Requires `PowerUser` or `Admin`. |
| **Delete a Daemon definition (`RefDataDaemons`)** | `/daemons`, `DELETE /RefDataDaemons` | **A/R** | — | — | — | — | **`Admin` only.** |
| **Link / Unlink a Daemon to/from a Server (`ServerDaemons`)** | `/servers`, `POST / DELETE /ServerDaemons` | **A/R** | **R** | — | — | — | Requires `PowerUser` or `Admin`. |
| **Start / Stop / Restart a Daemon service on an Environment (`DaemonStatus`)** | `/environment/{name}/daemons`, `PUT /DaemonStatus` | **A/R** | — | — | **R** | — | Requires `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`) on that environment. |
| **Create an unmapped Container, Cloud Resource, or API Registration** | `POST /RefDataContainers`, `POST /RefDataCloudResources`, `POST /RefDataApiRegistrations` | **A/R** | **R** | — | — | — | Governed by `SharedResourceAccessPolicy`: requires `PowerUser` or `Admin`. |
| **Edit / Delete a Container, Cloud Resource, or API Registration** | `PUT / DELETE /RefDataContainers\|CloudResources\|ApiRegistrations` | **A/R** | **C** *(16)* | — | — | **R** *(16)* | *(16)* If unmapped (0 environments), requires `PowerUser` or `Admin`. If mapped to $\ge 1$ environments, requires `CanModifyEnvironment` (`Env Write` or `Env Owner`) on **every mapped environment** (or `Admin`). |
| **Map / Unmap a Container, Cloud Resource, or API Registration to an Environment** | `POST / DELETE /RefDataContainers\|CloudResources\|ApiRegistrations/{id}/environments/{envId}` | **A/R** | — | — | **R** | — | Requires `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`) on the target environment. |

---

### 4.7 Shared Scripts, Permissions, SQL Ports, Users & Platform Administration

| Feature / Action | UI Location / API Endpoint | Admin | PowerUser | Standard User | Object Protection & Notes |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Browse Scripts, Audit Logs, Analytics, Users, SQL Ports** | `/scripts`, `/scripts-audit`, `/variables-audit`, `/analytics`, `/users`, `/sql-ports` | **A/R** | **I** | **I** | Open to all signed-in users. |
| **Edit a shared Script definition (`RefDataScripts`)** | `/scripts`, `PUT /RefDataScripts/edit` | **A/R** | **R** | — | Requires `PowerUser` or `Admin`. |
| **Create a Permission definition (`RefDataPermission`)** | `/sql-roles`, `POST /RefDataPermission` | **A/R** | **R** | — | Requires `PowerUser` or `Admin`. |
| **Edit or Delete a Permission definition (`RefDataPermission`)** | `/sql-roles`, `PUT / DELETE /RefDataPermission` | **A/R** | — | — | **`Admin` only.** |
| **Create / Edit / Delete SQL Ports (`RefDataSqlPorts`)** | `/sql-ports`, `POST / PUT / DELETE /RefDataSqlPorts` | **A/R** | — | — | **`Admin` only.** |
| **Create a User / Group record (`RefDataUsers`)** | `/users`, `POST /RefDataUsers` | **A/R** | **R** | **R** | Registers a directory user/group in DOrc's `USERS` table (no role restriction at controller level). |
| **View & Manage Platform Configuration (`ConfigValues` / `RefDataConfig`)** | `/config-values` (Navbar: Administration → Configuration) | **A/R** | **I** *(17)* | **I** *(17)* | *(17)* Navbar tab is shown only to `Admin`; `POST`, `PUT`, and `DELETE` on `/ConfigValues` and `/RefDataConfig` are strictly **`Admin` only**. |

---

## 5. Key Asymmetries & "Gotchas" to Watch For

1. **`Environment Write` vs `Environment Owner` on Bundle Requests (`MakeLikeProd`) and Delete**:
   - Holding **Environment `Write`** lets you deploy individual builds, edit environment variables, attach/detach servers and databases, and even edit the environment's Access Control list.
   - However, **Queueing a Bundle Request (`MakeLikeProd`)**, **Deleting an Environment**, and **Cloning an Environment** (if you are not a `PowerUser`) explicitly require **Environment `Owner` or `Admin`**. If a user with `Write` tries to queue a Bundle Request, DOrc returns `403 Forbidden` naming the environment and its current Owner.
2. **`Environment Owner` vs `Project Owner`**:
   - On an **Environment**, `Owner` (`Allow = 4`) is a superset of `Write` (`CanModifyEnvironment` checks `Write || Owner`) and also grants `CanReadSecrets`.
   - On a **Project**, `Owner` (`Allow = 4`) **does not** grant `CanModifyProject` (`CanModifyProject` checks `Write` only). To edit a project, its components, or its ACL, you must hold **Project `Write`** (or `Admin`). Project `Owner` is used specifically as the privilege-escalation gate for granting `ReadSecrets` on that project and for Terraform project-owner operations.
3. **Shared Resource Blast-Radius Protection**:
   - Because a `Server`, `Database`, `Container`, `Cloud Resource`, or `API Registration` can be attached to multiple environments (for example, both `DEV` and `PROD`), DOrc requires you to hold `Write` or `Owner` on **every environment attached to that resource** before you can rename, edit, or delete the resource itself.
4. **Production Environment Hard Blocks**:
   - Even `Admin` cannot run a Bundle Request (`PUT /MakeLikeProd`) against an environment with `EnvironmentIsProd = true`, and even `Admin` cannot self-approve their own Terraform plan when `RequireSeparateApprover` applies.
