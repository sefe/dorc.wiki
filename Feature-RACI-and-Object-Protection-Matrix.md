# Feature RACI & Object Protection Matrix

This page is the authoritative, end-to-end **RACI and Object Protection reference** for every feature in DOrc. It maps:

1. **Global Directory Roles** (`Admin`, `PowerUser`, `Standard User`)
2. **Per-Object ACL Privileges** (`Environment Owner`, `Environment Write`, `Environment ReadSecrets`, `Project Owner`, `Project Write`, `Project ReadSecrets`, and `Deny`)
3. **Object-Level Protections & Guardrails** (`EnvironmentIsProd`, `Property.Secure`, Shared-Resource multi-environment locks, Disabled Components, and Terraform 4-Eyes Approval)

For narrative guidance and common user scenarios, see [Roles & Access Control](Roles-%26-Access-Control). For a single-page summary, see [Access Levels Cheat-Sheet](Access-Levels-Cheat-Sheet). For controller-by-controller HTTP endpoints, see [API Privilege Reference](API-Privilege-Reference).

---

## 1. What Are DOrc's Actual Security Covenants? (Guiding Principles)

DOrc is designed first and foremost as a **developer self-service platform**. Read visibility across non-secret metadata, deployments, logs, and audit history is open to all authenticated users, and engineering teams are empowered to create non-production environments, clone environments they work on, manage environment variables, and run bundle deployments without waiting on platform administrators.

Access restrictions exist **only** where one of DOrc's five core **Security Covenants** requires a hard boundary:

| # | Security Covenant | Guiding Principle & Enforcement |
| :---: | :--- | :--- |
| **1** | **Production Isolation**<br>(`EnvironmentIsProd = true`) | **Non-production users and environments must never be able to execute code against, inherit secrets from, or destroy a Production environment.**<br>• Creating or deleting a Production environment (`EnvironmentIsProd = true`) is strictly **`Admin`-only**.<br>• `EnvironmentIsProd` is immutable after creation (`PUT /RefDataEnvironments` always preserves the database value).<br>• Attaching a non-production child environment to a Production parent environment (`SetParentForEnvironment`) is blocked (`403 Forbidden`) for non-Admins so a non-prod environment cannot inherit Production variables or secrets.<br>• Destructive Bundle Requests (`PUT /MakeLikeProd`) are hard-blocked (`403 Forbidden`) against any Production environment, even for `Admin`. |
| **2** | **Explicit-Only Secret Confidentiality**<br>(`Property.Secure = true` & `ReadSecrets`) | **`ReadSecrets` is always explicit and is never implied by any other role or access level.**<br>• Decrypted values for `Property.Secure = true` variables are returned **only** when the caller holds an explicit `AccessLevel.ReadSecrets` (`0x02`) ACL grant on the target object (with `Deny == 0`).<br>• Neither `Admin`, `PowerUser`, `Environment Owner`, `Project Owner`, `Environment Write`, nor `Project Write` implicitly grants `ReadSecrets`.<br>• **Anti-Escalation**: No user may grant, modify, or revoke `ReadSecrets` on an Environment or Project unless they are `Admin` or hold **both** `Owner` **and** explicit `ReadSecrets` on that object.Newly created or cloned Projects and Environments seed the creator with `Owner \| Write` only (never `ReadSecrets`). |
| **3** | **Governance vs. Operational Self-Service**<br>(`Owner` vs. `Write`) | **Ownership (`Owner`) governs object lifecycle and privilege delegation, while `Write` enables day-to-day operational self-service.**<br>• **`Owner` is a strict operational superset of `Write`**: both `CanModifyEnvironment` and `CanModifyProject` accept `Write \|\| Owner` (excluding `ReadSecrets`).<br>• **AD / Entra Group Ownership**: `IsEnvironmentOwner` and `IsProjectOwner` resolve ownership across both direct user claims (`Pid`, `Sid`, `oid`, `login`) and directory group memberships (`GetSidsForUser`), and strictly honour `Deny != 0`.<br>• **No Self-Promotion to `Owner`**: Only an existing `Owner` (or `Admin`) may grant/revoke the `Owner` bit, delete an ACL entry containing `Owner`, change the primary Environment Owner, or delete a non-production Environment. A principal with `Write` alone can manage `Write`/`Deny` entries for teammates but cannot touch `Owner` or `ReadSecrets`.<br>• **Developer Self-Service**: Any authenticated user can create a non-production environment (`EnvironmentIsProd = false`), and any user with `CanModifyEnvironment` (`Write`, `Owner`, or `Admin`) can clone an environment or run a non-production Bundle Request (`MakeLikeProd`). |
| **4** | **Shared Infrastructure Blast-Radius Protection**<br>(Servers, Databases, Containers, Cloud, APIs) | **A user on one environment must never be able to hijack, mutate, or delete infrastructure shared with another environment they do not control.**<br>• Attaching an existing Server or Database to an environment (`RefDataEnvironmentsDetails` `attach`), or editing/deleting a shared infrastructure record, requires `CanModifyEnvironment` (`Write`, `Owner`, or `Admin`) on **every environment currently mapped to that resource** (as well as the target environment when attaching). |
| **5** | **Deployment Safety Guardrails**<br>(Disabled Components & 4-Eyes Approval) | **Hard safety rails apply regardless of caller privilege.**<br>• Disabled components (`Component.IsEnabled = false`, including descendants of disabled containers) cannot be selected in the UI or queued via `POST /Request` (`400 Bad Request`).<br>• When `RequireSeparateApprover` applies (by default on `EnvironmentIsProd = true`), the user who submitted a Terraform deployment request cannot approve/confirm their own Terraform plan (`403 Forbidden`), even if they are `Admin`. |

---

## 2. Legend & RACI Definitions

In DOrc's authorization model, actions are governed by a combination of **Directory Role** (from Entra ID / Active Directory claims) and **Per-Object ACL** (stored per Environment or Project in the `AccessControl` table):

| Code | Meaning in DOrc |
| :--- | :--- |
| **A (Accountable / Approver)** | Owns the resource or platform governance (`Admin` globally; `Environment Owner` / `Project Owner` on a specific object). |
| **R (Responsible / Permitted)** | Can execute the action in the UI and REST API. |
| **C (Consulted / Conditional)** | Permitted **only** when combined with a specific object ACL or when an object protection condition is met (see the **Object Protection & Conditions** column). |
| **I (Informed / Read-Only)** | Can view the resource, status, logs, or audit trail, but cannot execute or mutate it. |
| **— (Denied)** | Blocked by UI state and/or HTTP `403 Forbidden`. |

---

## 3. Actor & Privilege Hierarchy

### 3.1 Global Directory Roles
| Role | Source | Summary of Authority |
| :--- | :--- | :--- |
| **Admin** | Directory group (`Admin` claim) | Platform administrator. Bypasses per-environment and per-project `Write` and `Owner` ACL checks (`SecurityObjectFilter.HasPrivilege` returns `true` for `Admin` **except** for `AccessLevel.ReadSecrets`). **Does not implicitly hold `ReadSecrets`** — reading decrypted secret variable values (`Property.Secure = true`) requires an explicit `ReadSecrets` ACL grant on the environment. Subject to hard safety guardrails (cannot run a Bundle Request against a Production environment; cannot self-approve a Production Terraform plan). |
| **PowerUser** | Directory group (`PowerUser` claim) | Can create new projects, non-production environments, variable definitions (`Properties`), global/unscoped variable values, daemon definitions, permission definitions, and unmapped shared resources, and can edit shared scripts and daemons. **Does not** bypass per-environment or per-project `Write` / `Owner` / `ReadSecrets` ACLs on existing resources. |
| **Standard User** | Any authenticated DOrc user | Universal **Read** access across projects, environments, deployments, non-secret variables, and audit history, plus **self-service creation of non-production environments** (`EnvironmentIsProd = false`). Must hold explicit per-environment or per-project ACL grants (`Write`, `Owner`, `ReadSecrets`) to deploy, read secrets, or modify existing resources. |

### 3.2 Per-Object Access Control List (ACL) Bitmask
Each **Environment** and **Project** is a `SecurityObject` with ACL entries matched against the caller's user SID/PID/OID/login and directory group SIDs (`GetSidsForUser`):

| Bit / Flag | Value | On an **Environment** | On a **Project** |
| :--- | :---: | :--- | :--- |
| **Write** | `1` (`0x01`) | Grants `CanModifyEnvironment`: deploy builds, queue non-prod Bundle Requests (`MakeLikeProd`), clone the environment, edit environment details, attach/detach servers/DBs/tenants, manage daemons, set variable values, and manage non-`Owner` / non-`ReadSecrets` entries in the environment's Access Control list. | Grants `CanModifyProject`: edit project metadata, component tree, deployment definitions, environment mappings, bundle steps, Terraform preview/inputs, and manage non-`Owner` / non-`ReadSecrets` entries in the project's Access Control list. |
| **ReadSecrets** | `2` (`0x02`) | **Explicit-only (`CanReadSecrets`)**: decrypt and view `Secure` variable values (`Property.Secure = true`) scoped to the environment. **Never implied** by `Admin`, `PowerUser`, `Owner`, or `Write`. Granting or revoking `ReadSecrets` on an environment requires (`Env Owner` **and** `Env ReadSecrets`) or `Admin`. | **Explicit-only (`CanReadSecrets`)**: stored in the project ACL. **Never implied** by `Admin`, `PowerUser`, `Owner`, or `Write`. Granting or revoking `ReadSecrets` on a project requires (`Project Owner` **and** `Project ReadSecrets`) or `Admin`. |
| **Owner** | `4` (`0x04`) | **Strict operational superset of `Write` (`CanModifyEnvironment`) + governance actions**: grants all `Write` capabilities plus Delete Non-Production Environment, Update Environment Owner, and granting/revoking `Owner` bits in `/AccessControl` (and granting/revoking `ReadSecrets` when combined with explicit `Env ReadSecrets`). Evaluates both direct user claims and **AD / Entra group SIDs**, and honours `Deny != 0`. **Does not** implicitly grant `ReadSecrets`. Enforced **1–2 Owner cap**. | **Strict operational superset of `Write` (`CanModifyProject`) + `IsProjectOwnerOrAdmin`**: grants all `Write` capabilities (editing project metadata, components, mappings, bundles, Terraform preview/inputs, and non-`Owner` ACL entries) plus granting/revoking `Owner` bits in `/AccessControl`, managing Terraform backend cutovers/unlocks, and (when combined with explicit `Project ReadSecrets`) granting/revoking `ReadSecrets`. Evaluates both direct user claims and **AD / Entra group SIDs**, and honours `Deny != 0`. **Does not** implicitly grant `ReadSecrets`. |
| **Deny** | Any bit `> 0` | **Explicit Deny**: if any matching ACL entry for the user/group has `Deny > 0`, `HasPrivilege`, `IsEnvironmentOwner`, `GetEnvironments`, `AccessibleEnvironmentsAccessLevel`, and variable-lookup SQL procedures reject access, overriding any `Allow` bits from other groups. For `ReadSecrets`, `Deny > 0` blocks even `Admin`. | Same as Environment — any `Deny > 0` overrides `Allow` bits across `HasPrivilege` and `IsProjectOwner` (and blocks even `Admin` for `ReadSecrets`). |

---

## 4. Object-Level Protections & Hard Guardrails

Even when a user holds a role or ACL privilege, DOrc enforces the following **Object Protections** on the target resource:

| Object Protection / Flag | Where Set | What It Protects & Enforces |
| :--- | :--- | :--- |
| **`EnvironmentIsProd = true`** (Production Environment) | Environment creation (`RefDataEnvironments`) | 1. **Creation & Deletion**: Only `Admin` can create or delete an environment with `EnvironmentIsProd = true` (`PowerUser` and `Environment Owner` are rejected with `403`).<br>2. **Immutable**: Cannot be toggled after creation (`PUT /RefDataEnvironments` preserves the persisted database flag).<br>3. **Parent-Child Hierarchy Boundary**: Attaching a non-production child environment (`EnvironmentIsProd = false`) to a Production parent environment (`EnvironmentIsProd = true`) via `SetParentForEnvironment` is blocked (`403 Forbidden`) for non-Admins so non-prod environments cannot inherit Production variables/secrets.<br>4. **Bundle Requests Blocked**: `/MakeLikeProd` (`PUT`) refuses to run against any `EnvironmentIsProd = true` target (`403 Forbidden`), even for `Admin` and `Environment Owner`.<br>5. **SQL Password Reset Disabled**: `Reset SQL Account Password for...` is disabled in the UI for production environments.<br>6. **Terraform 4-Eyes Approval**: By default, production environments require a **separate approver** for Terraform plans — the submitter cannot approve their own plan, even if they are `Admin`.<br>7. **Runner Identity**: Uses production deployment credentials. |
| **`Property.Secure = true`** (Secret Variable) | Variable definition (`/variables` / `Properties`) | 1. **Definition Flag**: Only `PowerUser` or `Admin` can create a property or toggle `Secure`.<br>2. **Encrypted at Rest**: Values are encrypted via `IPropertyEncryptor`.<br>3. **Explicit-Only Read Access**: Decrypted values are returned **only** to principals with an explicit `ReadSecrets` (`Allow & 2`) ACL entry and `Deny == 0` on the scoped environment. Neither `Admin`, `PowerUser`, `Owner`, nor `Write` implies `ReadSecrets`. Unauthorised callers receive masked/blank values (or `403` when querying only secret values).<br>4. **Privilege Escalation Guard**: Only `Env Owner`, `Admin`, or a user with `Env Write` who **already holds explicit `ReadSecrets`** on that Environment may grant, modify, or revoke `ReadSecrets` in `/AccessControl` (`Env Write` alone cannot self-grant `ReadSecrets`). |
| **Environment Minimum Owner Rule (`>= 1`) & Owner Lock** | Environment ACL (`/AccessControl` & `RefDataEnvironments`) | Every environment must have **at least 1** principal with the `Owner` (`Allow = 4`) bit (there is no maximum owner cap). Saving an ACL with `0` owners is rejected with `400 Bad Request`. Furthermore, only an existing `Owner` or `Admin` may add/remove the `Owner` bit or delete an ACL entry containing `Owner`. |
| **Shared Infrastructure Multi-Environment Lock** | `Servers`, `Databases`, `Containers`, `Cloud Resources`, `API Registrations` | Infrastructure records can be mapped to multiple environments.<br>• **Attach** to environment $E$: requires `CanModifyEnvironment` (`Write`, `Owner`, or `Admin`) on $E$ **and** on **every environment already attached to that record** (preventing a user on `DEV` from attaching a `PROD` Server or Database to `DEV`).<br>• **Detach** from environment $E$: requires `CanModifyEnvironment` on $E$.<br>• **Edit or Delete** the shared record itself: requires `CanModifyEnvironment` on **every environment currently attached to that record** (or `Admin`).<br>• **Unmapped records** (attached to 0 environments): `Containers`, `Cloud Resources`, and `API Registrations` require `PowerUser` or `Admin` to create/edit/delete; unattached `Servers` and `Databases` can be created by any signed-in user. |
| **`Component.IsEnabled = false`** (Disabled Component) | Project Component Tree (`RefDataProjects`) | 1. **Deploy UI**: Checkbox is disabled and badged `Disabled`; cannot be selected directly, via parent container cascade, via build bundle (`bundle.json`), or via URL `componentId` preselection.<br>2. **Container Inheritance**: Disabling a parent container component automatically disables all of its descendant components.<br>3. **API Guard**: `POST /Request` rejects any deployment request containing a disabled component (`400 Bad Request`). |
| **Shared Component Lock (`Projects.Count > 1`)** | Component linked to $>1$ Project | `DeploymentDefinitions` marks components shared across multiple projects as `CanEdit = false` so editing one project's definition does not silently mutate another project. |
| **Terraform Separate Approver (`RequireSeparateApprover`)** | `TerraformController` (`Confirm`) | When enabled globally or on `EnvironmentIsProd = true` environments, the user who submitted the deployment request (`Submitter`) is forbidden (`403`) from confirming/approving the generated Terraform plan (`DOMAIN\user` and `user@domain` canonicalised to the same principal). |
| **`ConfigValue.IsSecured` / `IsForProd`** | `/config-values` (`ConfigValues` / `RefDataConfig`) | Platform configuration values are readable by signed-in users (with secured values masked), but creating, editing, or deleting configuration values is strictly **`Admin`-only**. |

---

## 5. Comprehensive Feature RACI Matrix

### 5.1 Deployments, Bundles & Runtime Monitoring

| Feature / Action | UI Location / API Endpoint | Admin | PowerUser (no ACL) | Standard User (no ACL) | Env `Write` | Env `Owner` | Env `ReadSecrets` | Project `Write` | Project `Owner` | Object Protection & Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Browse projects, environments, builds & request monitor** | `/deploy`, `/monitor-requests`, `GET /RequestStatuses` | **A/R** | **I** | **I** | **I** | **I** | **I** | **I** | **I** | Open to all signed-in users. |
| **Queue a deployment (PowerShell or Terraform)** | `/deploy`, `POST /Request` | **A/R** | — | — | **R** | **R** | — | **R** *(1)* | **R** *(1)* | *(1)* `RequestService` allows `CanModifyProject` (`Project Write` / `Project Owner`) **or** `CanModifyEnvironment` (`Env Write` / `Env Owner` / `Admin`). Disabled components (`IsEnabled = false`) are rejected (`400`). |
| **Cancel / Pause / Resume a pending or running deployment** | `/monitor-requests`, `/monitor-result`, `PUT /Request/cancel\|pause\|resume` | **A/R** | — | — | **R** | **R** | — | **R** *(1)* | **R** *(1)* | Requires modify rights (`Write` or `Owner`) on the request's project or target environment (`UserEditable` on the request row). |
| **Restart a completed/failed deployment** | `/monitor-requests`, `/monitor-result`, `POST /Request/restart` | **A/R** | — | — | **R** | **R** | — | **R** *(1)* | **R** *(1)* | Requires modify rights (`Write` or `Owner`) on the request's project or target environment. |
| **Copy Environment Builds (`CopyEnvBuild`)** | `PUT /CopyEnvBuild/*` | **A/R** | — | — | **R** | **R** | — | — | — | Requires `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`) on the **target** environment. |
| **Queue a Bundle Request (Make Like Prod)** | Environment Control Center → `Bundle Request...`, `PUT /MakeLikeProd` | **A/R** *(2)* | — | — | **R** *(2)* | **R** *(2)* | — | — | — | *(2)* **Blocked (`403`) if `EnvironmentIsProd = true`**, even for `Admin`/`Env Owner`. On non-production environments, allowed for any user with `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`). |
| **View Terraform plan & diff** | `/monitor-result`, `GET /Terraform/plan/{id}` | **A/R** | — | — | **R** | **R** | — | — | — | Requires `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`) on the request's target environment. |
| **Approve / Confirm a Terraform plan** | `/monitor-result`, `POST /Terraform/plan/{id}/confirm` | **A/R** *(3)* | — | — | **R** *(3)* | **R** *(3)* | — | — | — | *(3)* **4-Eyes Protection**: on `EnvironmentIsProd = true` (or when configured), the request submitter **cannot** approve their own plan (`403`), even if `Admin`. |
| **Discard / Reject a Terraform plan** | `/monitor-result`, `POST /Terraform/plan/{id}/discard` | **A/R** | — | — | **R** | **R** | — | — | — | Requires `CanModifyEnvironment` on the target environment (submitter *may* discard their own plan). |

---

### 5.2 Environments & Environment Control Center

| Feature / Action | UI Location / API Endpoint | Admin | PowerUser (no ACL) | Standard User (no ACL) | Env `Write` | Env `Owner` | Env `ReadSecrets` | Object Protection & Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **View environment metadata, history, servers, DBs, daemons, tenants, components** | `/environments`, `/environment/{name}/*`, `GET /RefDataEnvironments*` | **A/R** | **I** | **I** | **I** | **I** | **I** | Open to all signed-in users. |
| **Create a Non-Production environment (`EnvironmentIsProd = false`)** | `/environments`, `POST /RefDataEnvironments` | **A/R** | **R** | **R** | **R** | **R** | **R** | **Self-service** for any authenticated user. Creator is seeded with `Owner \| Write` (never implicit `ReadSecrets`). |
| **Create a Production environment (`EnvironmentIsProd = true`)** | `/environments`, `POST /RefDataEnvironments` | **A/R** | — | — | — | — | — | **`Admin` only.** Non-Admin users are rejected with `403`. |
| **Edit environment details (Description, FileShare, ThinClient, Notes, etc.)** | `/environment/{name}/metadata`, `PUT /RefDataEnvironments` | **A/R** | — | — | **R** | **R** | — | Requires `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`). `EnvironmentIsProd` is immutable and preserved from the database. |
| **Set or detach Parent Environment (variable inheritance hierarchy)** | `/environment/{name}/metadata`, `PUT /RefDataEnvironmentsDetails/SetParentForEnvironment` | **A/R** | — | — | **C** *(4)* | **C** *(4)* | — | *(4)* Requires `CanModifyEnvironment` on **both** the child and parent environments. Non-Admin users are blocked (`403`) from attaching a non-production child environment to a Production (`EnvironmentIsProd = true`) parent environment. |
| **Clone an environment** | `/environments`, `POST /RefDataEnvironments/Clone` | **A/R** | **R** *(5)* | — | **R** *(5)* | **R** *(5)* | — | *(5)* Allowed for `Admin`, `PowerUser` (any source env), or any user with `CanModifyEnvironment` (`Env Write` or `Env Owner`) on the source environment. Cloned environment is always non-prod (`EnvironmentIsProd = false`) and grants the caller `Owner \| Write` (without `ReadSecrets`). |
| **Delete a Non-Production environment (`EnvironmentIsProd = false`)** | Environment Control Center → `Delete Environment...`, `DELETE /RefDataEnvironments` | **A/R** | — | — | — | **R** | — | **Requires `Env Owner` or `Admin`.** `Env Write` alone cannot delete an environment. |
| **Delete a Production environment (`EnvironmentIsProd = true`)** | `DELETE /RefDataEnvironments` | **A/R** | — | — | — | — | — | **Strictly `Admin` only.** `Env Owner` is rejected with `403 Forbidden`. |
| **Update environment owner directly (`owner/{id}`)** | `PUT /RefDataEnvironmentsUsers/owner/{id}` | **A/R** | — | — | — | **R** | — | Requires `Env Owner` or `Admin`. |
| **Reset SQL Account Password on behalf of an App User** | Environment Control Center → `Reset SQL Account Password for...`, `PUT /ResetAppPassword/ForUser` | **A/R** *(6)* | — | — | **C** *(6)* | **R** *(6)* | — | *(6)* Endur environments only. UI button requires `Env Owner` or `Admin` **and** `EnvironmentIsProd = false`. Self-service endpoint (`/ResetAppPassword/ForUser`) checks `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`). |

---

### 5.3 Projects, Component Trees, Bundles & Terraform Backends

| Feature / Action | UI Location / API Endpoint | Admin | PowerUser (no ACL) | Standard User (no ACL) | Project `Write` | Project `Owner` | Project `ReadSecrets` | Object Protection & Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Browse projects, component trees, deployment definitions & history** | `/projects`, `/deployment-definitions`, `GET /RefDataProjects*` | **A/R** | **I** | **I** | **I** | **I** | **I** | Open to all signed-in users. (`DeploymentDefinitions` scopes to projects where user has `CanModifyProject` or accessible mapped environments.) |
| **Create a new project** | `/projects`, `POST /RefDataProjects` | **A/R** | **R** | — | — | — | — | Requires `PowerUser` or `Admin`. Creator is automatically granted `Project Owner` + `Project Write` (`AccessLevel.Owner \| AccessLevel.Write`, without `ReadSecrets`) on the new project. |
| **Edit project metadata, ADO build regex, or component tree** | `/project-ref-data`, `/deployment-definitions`, `PUT /RefDataProjects`, `POST /RefData` | **A/R** | — *(7)* | — | **R** | **R** *(8)* | — | *(7)* `PowerUser` without `Project Write` or `Project Owner` cannot edit an existing project.<br>*(8)* `CanModifyProject` accepts both `Project Write` and `Project Owner` (or `Admin`).<br>• Shared components (`Projects.Count > 1`) are locked (`CanEdit = false`). |
| **Delete a project** | `/projects`, `DELETE /RefDataProjects/{id}`, `DELETE /RefData` | **A/R** | **C** *(9)* | — | **C** *(9)* | **C** *(9)* | — | *(9)* `DELETE /RefDataProjects/{id}` allows `Admin` **or** (`PowerUser` **and** `CanModifyProject`). `DELETE /RefData` is `Admin`-only. |
| **Map / unmap environments to a project** | `/project-envs`, `POST / DELETE /RefDataProjectEnvironmentMappings` | **A/R** | — | — | **R** | **R** | — | Requires `CanModifyProject` (`Project Write`, `Project Owner`, or `Admin`). |
| **Create / edit / delete Bundle steps on a project** | `/project-envs/{id}/bundles`, `POST / PUT / DELETE /BundledRequests` | **A/R** | — | — | **R** | **R** | — | Requires `CanModifyProject` (`Project Write`, `Project Owner`, or `Admin`) on the owning project. |
| **Preview Terraform Upgrade & Save Environment Terraform Inputs** | `/project-ref-data`, `POST /Terraform/upgrade/preview`, `PUT /Terraform/environment-inputs` | **A/R** | — | — | **C** *(10)* | **C** *(10)* | — | *(10)* Requires `CanModifyProject` (`Project Write`, `Project Owner`, or `Admin`) **and** `CanModifyEnvironment` on the target environment. |
| **Manage Terraform Backend Cutovers & State Unlocks** | `/project-ref-data`, `TerraformController`, `TerraformBackendCutoversController` | **A/R** | — | — | — | **C** *(11)* | — | *(11)* Terraform state unlock / backend operations require `IsProjectOwnerOrAdmin` (`Project Owner` or `Admin`) plus `CanModifyEnvironment` on the target environment; cutover controller endpoints require `Admin`. |

---

### 5.4 Variables (Property Definitions & Scoped Property Values)

| Feature / Action | UI Location / API Endpoint | Admin | PowerUser (no ACL) | Standard User (no ACL) | Env `Write` | Env `Owner` | Env `ReadSecrets` | Object Protection & Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **View variable definitions (`Properties`)** | `/variables`, `GET /Properties`, `GET /RefDataProperties` | **A/R** | **I** | **I** | **I** | **I** | **I** | Open to all signed-in users. |
| **Create / edit / delete a variable definition (`Name`, `Secure`, `IsArray`)** | `/variables`, `POST / PUT / DELETE /Properties` | **A/R** | **R** | — | — | — | — | Requires `PowerUser` or `Admin`. Toggling `Secure` or `IsArray` on a variable definition is a global schema change. |
| **Read non-secret variable values (`Property.Secure = false`)** | `/variables-value-lookup`, `/environment/{name}/variables`, `GET /PropertyValues` | **A/R** | **I** | **I** | **I** | **I** | **I** | Open to all signed-in users. |
| **Read secret variable values (`Property.Secure = true`)** | `/variables-value-lookup`, `/environment/{name}/variables`, `GET /PropertyValues` | **C** *(12)* | — | — | — | **C** *(12)* | **R** *(12)* | *(12)* **Explicit-Only `ReadSecrets`**: requires an explicit `Env ReadSecrets` (`Allow & 2`, `Deny == 0`) ACL grant on the scoped environment. Neither `Admin` nor `Env Owner` implicitly grants `ReadSecrets`. Unauthorised callers receive masked/empty values (or `403` if all requested values are secret). (Global/unscoped secret values require `Admin`.) |
| **Create / update / delete an environment-scoped variable value** | `/environment/{name}/variables`, `POST / PUT / DELETE /PropertyValues`, `PUT /RefDataScopedPropertyValues` | **A/R** | — | — | **R** | **R** | — | Requires `CanModifyPropertyValue` → `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`) on the target environment. |
| **Create / update / delete a default (unscoped / global) variable value** | `/variables-value-lookup`, `POST / PUT / DELETE /PropertyValues`, `PUT /RefDataScopedPropertyValues`, `GET /RefDataSearchPropertyValues` (`PropertyValueFilter = null`) | **A/R** | **R** *(13)* | — | — | — | — | *(13)* When `PropertyValueFilter` is empty/unscoped (`__default` scope), `CanModifyPropertyValue` checks `IsPowerUser` or `IsAdmin` consistently across `/PropertyValues`, `/RefDataScopedPropertyValues`, and `/RefDataSearchPropertyValues`. |

---

### 5.5 Access Control Lists (`/AccessControl`)

| Feature / Action | UI Location / API Endpoint | Admin | PowerUser (no ACL) | Standard User (no ACL) | Env `Write` | Env `Owner` | Env `ReadSecrets` | Project `Write` | Project `Owner` | Object Protection & Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **View an Environment or Project Access Control list** | `Environment Access...` / `Project Access...`, `GET /AccessControl` | **A/R** | **I** | **I** | **I** | **I** | **I** | **I** | **I** | Any signed-in user can inspect who holds `Write`, `ReadSecrets`, `Owner`, or `Deny`. |
| **Edit an Environment ACL (grant/revoke `Write` or `Deny` only)** | `PUT /AccessControl` (`Type = Environment`) | **A/R** | — | — | **R** | **R** | — | — | — | `Env Write`, `Env Owner`, or `Admin` can add, modify, or delete non-`Owner`, non-`ReadSecrets` ACL entries. Must preserve **at least 1 Owner**. |
| **Grant / revoke `Owner` on an Environment (or delete an `Owner` ACL entry)** | `PUT /AccessControl` (`Type = Environment`) | **A/R** | — | — | — *(14)* | **R** *(14)* | — | — | — | *(14)* **Owner Lock**: only an existing `Env Owner` or `Admin` may add/remove the `Owner` bit or delete an ACL row that carries `Owner`. `Env Write` alone is rejected with `403`. |
| **Grant / revoke `ReadSecrets` on an Environment (or delete a `ReadSecrets` ACL entry)** | `PUT /AccessControl` (`Type = Environment`) | **A/R** | — | — | **C** *(15)* | **R** *(15)* | **C** *(15)* | — | — | *(15)* **Privilege Escalation Guard**: caller must be `Admin`, `Env Owner`, or hold **both** `Env Write` **and** explicit `Env ReadSecrets`. `Env Write` alone (without `ReadSecrets`) cannot grant or revoke `ReadSecrets`. (Note: holding `Admin` or `Env Owner` allows *granting* `ReadSecrets` in `/AccessControl`, which is audited, but **reading** secret values always requires the explicit `ReadSecrets` bit on the caller's ACL row.) |
| **Edit a Project ACL (grant/revoke `Write` only)** | `PUT /AccessControl` (`Type = Project`) | **A/R** | — | — | — | — | — | **R** | **R** *(16)* | *(16)* Both `Project Write` and `Project Owner` (or `Admin`) satisfy `CanModifyProject` and can manage non-`Owner`, non-`Deny` ACL entries. |
| **Grant / revoke `Owner` or `Deny` on a Project (or delete an `Owner`/`Deny` ACL entry)** | `PUT /AccessControl` (`Type = Project`) | **A/R** | — | — | — | — | — | — *(17)* | **R** *(17)* | *(17)* **Owner Lock**: only an existing `Project Owner` or `Admin` (`IsProjectOwnerOrAdmin`) may add/remove `Owner` or `Deny` bits or delete an ACL row that carries `Owner` or `Deny`. `Project Write` alone is rejected with `403`. |
| **Grant `ReadSecrets` on a Project** | `PUT /AccessControl` (`Type = Project`) | — *(18)* | — | — | — | — | — | — | — *(18)* | *(18)* Secret variables are scoped to Environments, not Projects; granting `ReadSecrets` on a Project ACL is rejected (`403`), though legacy Project ACL rows carrying `ReadSecrets` may be deleted by a Project Owner or Admin. |

---

### 5.6 Infrastructure & Shared Resources (Servers, Databases, Daemons, Containers, Cloud, APIs)

| Feature / Action | UI Location / API Endpoint | Admin | PowerUser (no ACL) | Standard User (no ACL) | Env `Write` / `Owner` (Target Env) | Env `Write` / `Owner` (ALL Mapped Envs) | Object Protection & Notes |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Browse Servers, Databases, Daemons, Containers, Cloud Resources, API Registrations** | `/servers`, `/databases`, `/daemons`, `GET /RefData*` | **A/R** | **I** | **I** | **I** | **I** | Open to all signed-in users. |
| **Create a new Server or Database record in the catalogue** | `/servers`, `/databases`, `POST /RefDataServers`, `POST /RefDataDatabases` | **A/R** | **R** | **R** | **R** | **R** | Creating an unattached Server or Database record in the catalogue is open to any signed-in user. |
| **Edit or Delete a Server or Database record** | `/servers`, `/databases`, `PUT / DELETE /RefDataServers`, `PUT / DELETE /RefDataDatabases` | **A/R** | **C** *(19)* | **C** *(19)* | — | **R** *(19)* | *(19)* **Multi-Environment Lock**: caller must hold `CanModifyEnvironment` (`Env Write` or `Env Owner`) on **every environment the Server/DB is attached to** (or be `Admin`). Databases must also be detached from all environments before deletion (`409 Conflict`). |
| **Attach a Server or Database to an Environment** | `/environment/{name}/servers\|databases`, `PUT /RefDataEnvironmentsDetails` (`action = attach`) | **A/R** | — | — | **C** *(20)* | **R** *(20)* | *(20)* Requires `CanModifyEnvironment` on the **target environment** **AND** on **every environment already mapped to that Server or Database** (or `Admin`). |
| **Detach a Server or Database from an Environment** | `/environment/{name}/servers\|databases`, `PUT /RefDataEnvironmentsDetails` (`action = detach`) | **A/R** | — | — | **R** | **R** | Requires `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`) on that specific environment. |
| **Manage Database App Users / Permissions on an Environment** | `/environment/{name}/users`, `PUT / POST / DELETE /RefDataUserPermissions` | **A/R** | — | — | **R** | **R** | Requires `CanModifyEnvironment` on the environment associated with that database. |
| **Create / Edit a Daemon definition (`RefDataDaemons`)** | `/daemons`, `POST / PUT /RefDataDaemons` | **A/R** | **R** | — | — | — | Requires `PowerUser` or `Admin`. |
| **Delete a Daemon definition (`RefDataDaemons`)** | `/daemons`, `DELETE /RefDataDaemons` | **A/R** | — | — | — | — | **`Admin` only.** |
| **Link / Unlink a Daemon to/from a Server (`ServerDaemons`)** | `/servers`, `POST / DELETE /ServerDaemons` | **A/R** | **R** | — | — | — | Requires `PowerUser` or `Admin`. |
| **Start / Stop / Restart a Daemon service on an Environment (`DaemonStatus`)** | `/environment/{name}/daemons`, `PUT /DaemonStatus` | **A/R** | — | — | **R** | **R** | Requires `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`) on that environment. |
| **Create an unmapped Container, Cloud Resource, or API Registration** | `POST /RefDataContainers`, `POST /RefDataCloudResources`, `POST /RefDataApiRegistrations` | **A/R** | **R** | — | — | — | Governed by `SharedResourceAccessPolicy`: requires `PowerUser` or `Admin`. |
| **Edit / Delete a Container, Cloud Resource, or API Registration** | `PUT / DELETE /RefDataContainers\|CloudResources\|ApiRegistrations` | **A/R** | **C** *(21)* | — | — | **R** *(21)* | *(21)* If unmapped (0 environments), requires `PowerUser` or `Admin`. If mapped to $\ge 1$ environments, requires `CanModifyEnvironment` (`Env Write` or `Env Owner`) on **every mapped environment** (or `Admin`). |
| **Map / Unmap a Container, Cloud Resource, or API Registration to an Environment** | `POST / DELETE /RefDataContainers\|CloudResources\|ApiRegistrations/{id}/environments/{envId}` | **A/R** | — | — | **R** | **R** | Requires `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`) on the target environment. |

---

### 5.7 Shared Scripts, Permissions, SQL Ports, Users & Platform Administration

| Feature / Action | UI Location / API Endpoint | Admin | PowerUser | Standard User | Object Protection & Notes |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Browse Scripts, Audit Logs, Analytics, Users, SQL Ports** | `/scripts`, `/scripts-audit`, `/variables-audit`, `/analytics`, `/users`, `/sql-ports` | **A/R** | **I** | **I** | Open to all signed-in users. |
| **Edit a shared Script definition (`RefDataScripts`)** | `/scripts`, `PUT /RefDataScripts/edit` | **A/R** | **R** | — | Requires `PowerUser` or `Admin`. |
| **Create a Permission definition (`RefDataPermission`)** | `/sql-roles`, `POST /RefDataPermission` | **A/R** | **R** | — | Requires `PowerUser` or `Admin`. |
| **Edit or Delete a Permission definition (`RefDataPermission`)** | `/sql-roles`, `PUT / DELETE /RefDataPermission` | **A/R** | — | — | **`Admin` only.** |
| **Create / Edit / Delete SQL Ports (`RefDataSqlPorts`)** | `/sql-ports`, `POST / PUT / DELETE /RefDataSqlPorts` | **A/R** | — | — | **`Admin` only.** |
| **Create a User / Group record (`RefDataUsers`)** | `/users`, `POST /RefDataUsers` | **A/R** | **R** | **R** | Registers a directory user/group in DOrc's `USERS` table (no role restriction at controller level). |
| **View & Manage Platform Configuration (`ConfigValues` / `RefDataConfig`)** | `/config-values` (Navbar: Administration → Configuration) | **A/R** | **I** *(22)* | **I** *(22)* | *(22)* Navbar tab is shown only to `Admin`; `POST`, `PUT`, and `DELETE` on `/ConfigValues` and `/RefDataConfig` are strictly **`Admin` only**. |

---

## 6. Key Design Invariants & Notes

1. **Explicit-Only `ReadSecrets` (Never Implied)**:
   - `AccessLevel.ReadSecrets` (`0x02`) is strictly orthogonal to `Admin`, `PowerUser`, `Owner`, and `Write`. Holding `Admin` or `Owner` does **not** decrypt `Property.Secure = true` values unless the principal (or one of their AD/Entra groups) holds an explicit `ReadSecrets` ACL grant on that object with `Deny == 0`.
   - Only `Env Owner`, `Admin`, or a user with `Env Write` who **already holds explicit `ReadSecrets`** on the environment can grant or revoke `ReadSecrets` in `/AccessControl` (`Env Write` alone cannot self-grant `ReadSecrets`).
2. **`Owner` is a Strict Operational Superset of `Write` (With AD Group Support)**:
   - On both **Environments** and **Projects**, `Owner` (`Allow = 4`) includes all operational capabilities of `Write` (`CanModifyEnvironment` and `CanModifyProject` both accept `Write || Owner`), and `IsEnvironmentOwner` / `IsProjectOwner` evaluate both direct user identities and AD/Entra group SIDs (`GetSidsForUser`) while enforcing `Deny != 0`.
   - Conversely, `Write` alone **cannot** add/remove `Owner` bits, delete `Owner` ACL rows, change the primary environment owner, or delete an environment.
3. **Developer Self-Service for Non-Production Environments**:
   - Creating a non-production environment (`EnvironmentIsProd = false`) is open to any authenticated user, and cloning an environment or running a Bundle Request (`MakeLikeProd`) on a non-production environment is open to any user with `CanModifyEnvironment` (`Env Write`, `Env Owner`, or `Admin`).
4. **Shared Resource & Hierarchy Blast-Radius Protection**:
   - Attaching a `Server` or `Database` to an environment—or editing/deleting any shared resource—requires `CanModifyEnvironment` on **every environment mapped to that resource**.
   - Linking a parent-child environment hierarchy (`SetParentForEnvironment`) requires `CanModifyEnvironment` on **both** environments and blocks non-Admin users from linking a non-production child to a Production parent.
5. **Production Environment Hard Blocks**:
   - Creating or deleting an environment with `EnvironmentIsProd = true` is strictly `Admin`-only; `EnvironmentIsProd` cannot be mutated via `PUT`; `PUT /MakeLikeProd` is hard-blocked on Production environments even for `Admin`; and Terraform `RequireSeparateApprover` blocks self-approval even for `Admin`.
