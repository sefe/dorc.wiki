# Why use DOrc

This page is a quick overview of what DOrc gives you that a vanilla
Azure DevOps pipeline doesn't, and where you'd reach for one over the
other. It's intended as a read-once orientation for new users and
teams evaluating DOrc.

## Where DOrc earns its keep

- **Environment as a first-class concept.** An environment in DOrc has
  servers, databases, daemons, owners, an access list, a history of
  who deployed what, and its own variable values. You don't reinvent
  this per pipeline; it's the central object.

- **One front door for every project.** Every team's projects appear in
  the same UI on `/projects`, with the same component-tree model. A
  release manager can deploy a service they didn't author by clicking
  a few combos — they don't need to learn each team's bespoke YAML.

- **Variables that resolve at deploy time.** Lookups like
  `$DbServer_AppDB$` and `$ServerNames_WebServer$` are populated from
  the environment's configuration at the moment of deployment. Move a
  database, restore an environment, add a server — every variable
  built on top of those lookups follows along.

- **Real, granular access control.** Read access is open. Deploying,
  editing variables, revealing secret values and managing access are
  separate privileges, granted per environment / per project, to AD/
  Entra users or groups. See
  [Roles & Access Control](Roles-%26-Access-Control).

- **Owned environments.** Every environment has at least one (and at
  most two) owners. There's always someone responsible.

- **Audit by default, for most changes.** Variable changes,
  deployments, project edits, script edits, and environment
  access-list changes are recorded with the before/after, who, and
  when. See [Audit & History](Audit-and-History) for where each one
  lives — and for the specific things (bundle definitions, project
  access-list changes) that aren't currently covered.

- **Per-request property overrides.** You can override variables for
  a single deployment without changing the environment's stored value,
  for one-off corrections.

- **Built on a generic script library.** Most projects use the
  open-source [Generic Project Scripts](Generic-Project-Scripts)
  rather than writing bespoke deployment code, so installing a new
  service in DOrc tends to be configuration, not coding. Components
  can also run Terraform directly, for infrastructure-as-code work
  alongside PowerShell-based deployments — see [Architecture](Architecture).

- **Bulk variable management from PowerShell.** Export, edit, import a
  CSV — see [Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29).

- **Real-time progress and per-component logs.** `/monitor-requests`
  is the single dashboard for live and historical requests, updated
  live over SignalR.

- **Highly available.** Run multiple Monitor instances so a host
  going down doesn't stop deployments. DOrc serialises requests per
  environment, so the same environment is never deployed to twice in
  parallel. See [Monitor High Availability](Monitor-High-Availability).

## Where Azure DevOps still wins

- **Build pipelines.** DOrc deploys artefacts; it doesn't build them.
  Azure DevOps owns CI.
- **YAML-as-code workflows.** If you want your deployment definition
  living next to the source code, with PR review and commit history,
  YAML pipelines are still the natural fit. DOrc's project / component
  tree lives in the DOrc database and is changed via the API or UI.
- **Lightweight one-off jobs.** A simple "run this script as a
  service principal once a week" task can be a pipeline; it doesn't
  need the project / environment scaffolding DOrc imposes.

## When to use which

| Use DOrc when…                                                         | Use a pipeline when…                                                |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------- |
| You need the same deployment to land in many environments cleanly.     | You have a one-off operation tied to a single environment.          |
| Different people deploy different builds, with auditing and approvals. | The same person who wrote the change is the only one running it.    |
| Environments have shared infrastructure (DB types, server roles).      | The job is hermetic — no environment-specific lookups.              |
| Secrets / variables need per-environment overrides.                    | Configuration is captured in the pipeline definition itself.        |
| You want a non-developer release manager to drive deployment.          | Only the build author runs it.                                      |

## Frequently used pages in DOrc

- `/deploy` — start a deployment.
- `/monitor-requests` — live and historical deployments.
- `/environments` — environments and their variables, servers, access.
- `/projects` — project list, component trees, ADO link.
- `/variables` — the catalogue of variable definitions.
- `/projects/audit`, `/variables/audit`, `/scripts/audit`, `/daemons/audit` — per-area audit trails (see [Audit & History](Audit-and-History)).
- `/configuration` — DOrc-wide configuration (admin / operator only).
