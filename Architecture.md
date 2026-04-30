# Architecture

This page is a quick map of the parts of DOrc you'll see day-to-day,
and what each one does.

## The pieces

DOrc is made up of four cooperating services, plus a SQL Server database.

| Component       | What it is                                | What you'll notice                                                                                              |
| --------------- | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Web UI**      | The DOrc website.                         | Where you launch deployments, browse environments, edit variables, and look at history. The whole user journey. |
| **API**         | A REST service behind the website.        | Used by the UI; also reachable directly for scripted automation (Postman, the DOrc PowerShell module, CI jobs). |
| **Monitor**     | A background service that picks up work.  | When you click *Deploy*, the request lands in the database; the Monitor sees it and assigns it to a Runner.     |
| **Runner**      | An agent that executes PowerShell.        | Runs on each DOrc deployment node. Pulls scripts and artefacts, and runs them as the configured deploy account. |
| **Database**    | SQL Server.                               | Source of truth for projects, environments, variables, requests, audit and access lists.                        |

## How a deployment moves through the system

1. You sign in to the **Web UI** and create a *deployment request* —
   pick a project, environment, build, and which components to run.
2. The UI calls the **API**, which writes the request to the **database**
   and returns a request ID. You can already track it on the
   *Monitor Requests* page.
3. The **Monitor** sees the new request, decides which Runner host
   should pick it up, and dispatches the work.
4. A **Runner** pulls the build artefacts, resolves the environment's
   variables (including any per-request overrides), and runs the
   project's PowerShell scripts in order, as the appropriate deploy
   account.
5. The Runner reports each step's result back to the API. The Web UI
   updates live as deployments progress — status changes appear
   without you refreshing the page.
6. Logs from the run are aggregated and shipped to the central
   logging platform (if your organisation has one configured), and a
   permanent audit record stays in the DOrc database.

## What's around the edges

- **Azure DevOps** — DOrc looks up build definitions and downloads build
  artefacts from your Azure DevOps Server / Azure DevOps Services. Each
  DOrc project is linked to one or more Azure DevOps projects via a
  build-name regex. See
  [Linking Azure DevOps Builds](Linking-Azure-DevOps-Builds).
- **Entra ID / Active Directory** — DOrc identifies you, your roles
  (`Admin`, `PowerUser`) and your group membership from your sign-in
  token. Per-environment and per-project access can be granted to
  individual users *or* to AD/Entra groups.
- **Target servers** — application servers, database servers, MQ
  brokers, file shares, etc. The Runner reaches them as the deploy
  account; see [Deploy Account](Deploy-Account).

## High-level diagram

![DOrc architecture](https://github.com/user-attachments/assets/bb7a9864-61f9-4f02-80b6-50afcab1a802)

## Where things live in the UI

| Page                  | What it's for                                                                |
| --------------------- | ---------------------------------------------------------------------------- |
| `/deploy`             | Pick a project / environment / build and launch a deployment.                |
| `/monitor-requests`   | Live and historical deployment requests, with status and logs.               |
| `/projects`           | Browse projects, edit their components, and link them to Azure DevOps.       |
| `/environments`       | Browse environments. Drill in to manage variables, servers, and access.      |
| `/variables`          | The catalogue of variable definitions (names, secure flag, array flag).      |
| `/scripts`            | The catalogue of PowerShell scripts that components run.                     |
| `/databases`          | Database definitions used by environments — referenced via `$DbServer_Type$`. |
| `/daemons`            | Long-running daemons attached to servers.                                    |
| `/projects/audit`, `/variables/audit`, `/scripts/audit`, `/daemons/audit` | Per-area audit trails. There's no single "/audit" page — see [Audit & History](Audit-and-History). |
| `/about`              | Build information for this DOrc instance.                                    |
