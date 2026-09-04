# Architecture

**Audience:** anyone who wants to understand how DOrc's services fit
together — users curious what happens after they click *Deploy*, and
operators/integrators planning how to run or extend a DOrc instance.

This page is a logical map of the components, not a reproduction of any
specific organisation's deployment topology. Every component below is
backed by a project in the [`sefe/dorc`](https://github.com/sefe/dorc)
repository on `main`.

## The pieces

| Component            | What it is                                                        | What you'll notice                                                                                                       |
| --------------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------- |
| **Web UI**            | A TypeScript/Lit front end using Vaadin components (`dorc-web`).   | Where you launch deployments, browse environments, edit variables, and look at history.                                   |
| **API**               | An ASP.NET Core 8 REST API (`Dorc.Api`), also hosting a SignalR hub. | Used by the UI; also reachable directly for scripted automation. Serves the OpenAPI/Swagger document used to generate clients. |
| **Monitor**           | A background service (`Dorc.Monitor`) that picks up queued work.  | When you click *Deploy*, the request lands in the database; the Monitor sees it and assigns it to a Runner.               |
| **Runner**            | An agent (`Dorc.Runner`) that executes PowerShell script groups.  | Runs on each DOrc deployment node. Pulls scripts and artefacts, and runs them as the configured deployment identity.       |
| **Terraform Runner**  | An agent (`Dorc.TerraformRunner`) that executes Terraform plans.  | Used by components configured with a Terraform component type instead of a PowerShell script. Pulls its Terraform source from a shared folder, a Git repository, or Azure DevOps/GitHub build artefacts. |
| **Database**          | SQL Server.                                                       | Source of truth for projects, environments, variables, requests, audit and access lists.                                   |

Legacy Windows-only components (an older .NET Framework 4.8 runner and
related tooling) still exist in the solution for backward compatibility;
new work targets the .NET 8 `Dorc.Runner` and `Dorc.TerraformRunner`.

## How a deployment moves through the system

1. You sign in to the **Web UI** and create a *deployment request* —
   pick a project, environment, build, and which components to run.
2. The UI calls the **API**, which writes the request to the **database**
   and returns a request ID. You can already track it on the
   *Monitor Requests* page.
3. The **Monitor** picks up the new request. In a multi-instance (HA)
   setup, Monitor instances coordinate so exactly one of them owns each
   environment at a time — see
   [Monitor High Availability](Monitor-High-Availability).
4. The Monitor dispatches the work to a **Runner** (PowerShell
   components) or **Terraform Runner** (Terraform components) on the
   target deployment node.
5. The Runner pulls the build artefacts, resolves the environment's
   variables (including any per-request overrides), and runs the
   project's components in order, under the configured deployment
   identity. See [Deployment Identities](Deployment-Identities).
6. Progress is reported back to the API, which pushes live updates to
   the Web UI over **SignalR** — status changes appear without
   refreshing the page while the connection is live. The deployment
   itself runs independently of this — if the SignalR connection
   drops, the Runner keeps executing and the API keeps recording
   progress regardless; the browser just stops receiving live updates
   until SignalR reconnects (automatically, or on your next page
   load/refresh). There is no separate polling fallback in the
   browser.
7. Deployment output is indexed into **OpenSearch** for searchable
   logs, and a permanent audit record stays in the SQL Server database.

## Optional and supporting integrations

| Integration                     | Role                                                                                                  | Required? |
| -------------------------------- | ------------------------------------------------------------------------------------------------------ | --------- |
| **Azure DevOps**                 | Build/pipeline lookup and artefact download; also a Terraform source option. See [Linking Azure DevOps Builds](Linking-Azure-DevOps-Builds). | Effectively required for most projects. |
| **OAuth identity provider**      | Authenticates users and API callers; issues the bearer tokens the UI, API, and CLI tools use. Windows-integrated authentication remains available for legacy compatibility. See [Authentication and API Clients](Authentication-and-API-Clients). | One of OAuth / Windows auth is required. |
| **OpenSearch**                   | Stores and indexes deployment logs for the Monitor Requests view.                                     | Required. |
| **Kafka**                        | Optional distributed coordination for Monitor high availability and an event-notification substrate for request lifecycle/result events. Without it, a single Monitor instance runs in a database-poll fallback mode. | Optional. |
| **SignalR (self-hosted or Azure SignalR Service)** | Pushes live deployment status to the Web UI. If the connection drops, the browser view can go stale until it reconnects or you refresh — the deployment itself is unaffected. | Required (can be backed by Azure SignalR Service). |
| **Secret provider**              | Configuration supports resolving secret values (for example connection strings, client secrets) from an external secret store rather than storing them in plain configuration. | Optional. |

DOrc does not prescribe *which* target systems a deployment reaches —
application servers, database servers, message brokers, file shares,
and so on are whatever your projects' PowerShell or Terraform components
are written to reach.

## Where things live in the UI

| Page                  | What it's for                                                                |
| --------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `/deploy`             | Pick a project / environment / build and launch a deployment.                |
| `/monitor-requests`   | Live and historical deployment requests, with status and logs.               |
| `/projects`           | Browse projects, edit their components, and link them to Azure DevOps.       |
| `/environments`       | Browse environments. Drill in to manage variables, servers, and access.      |
| `/variables`          | The catalogue of variable definitions (names, secure flag, array flag).      |
| `/scripts`            | The catalogue of PowerShell scripts that components run.                     |
| `/databases`          | Database definitions used by environments — referenced via `$DbServer_Type$`. |
| `/daemons`            | Long-running daemons attached to servers.                                    |
| `/projects/audit`, `/variables/audit`, `/scripts/audit`, `/daemons/audit` | Per-area audit trails. There's no single "/audit" page — see [Audit & History](Audit-and-History). |
| `/about`              | Currently redirects to `/analytics` (deployment analytics dashboards) rather than showing build/version information — see [Release Notes](Release-Notes). |

## Source of truth

This page describes the logical architecture on `main`. Configuration
values, exact deployment topology, and infrastructure sizing are
specific to each DOrc instance and are not published here — see
[Installation and Configuration](Installation-and-Configuration).

## Related

- [Why use DOrc](Why-use-DOrc)
- [Integrations](Integrations)
- [Deployment Node Setup](Deployment-Node-Setup)
- [Monitor High Availability](Monitor-High-Availability)
- [Authentication and API Clients](Authentication-and-API-Clients)
