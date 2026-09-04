# Glossary

The terms used across DOrc, with one-line definitions and a pointer
to where to read more. Several of these sound interchangeable
(*property* vs *variable*, *project* vs *bundle*) — they aren't.

> Italicised or bold terms in a definition are usually defined
> elsewhere on this page — chase forward as needed.

---

**Access list** — Per-resource list of who has which privilege on a
project or environment. Owners administer it.

**Admin** — Top-level role granted via your directory (Entra / AD).
Bypasses every per-resource check. Operates DOrc at the platform
level. See [Roles & Access Control](Roles-%26-Access-Control).

**Audit** — DOrc's record of who changed what and when. Universal
read access; never modified after the fact. See
[Audit & History](Audit-and-History).

**Build** — A specific successful run of an Azure DevOps pipeline,
identified by build number, that produced deployable artefacts.

**Build Definition** — An Azure DevOps build pipeline. DOrc filters
the pipelines in your *Azure DevOps Project(s)* through your
project's *Build Definition Regex* to decide which builds appear in
the deploy picker.

**Build Definition Regex** — Per-project field that DOrc matches
against pipeline names to decide which builds appear in the deploy
picker. See [Linking Azure DevOps Builds](Linking-Azure-DevOps-Builds).

**Bundle** — A named, ordered sequence of pre-recorded operations on
a project, typically used to refresh a non-prod environment from
prod. See [Bundles](Bundles).

**Component** — A node in a project's component tree. A component
points at a PowerShell script (or a Terraform configuration) and
runs on deployment. Components nest, so deploying a parent can
deploy its children.

**Data backup** — One of the database snapshots a bundle run can
restore from. Sourced from the project's `SourceDatabase`.

**Privilege** — A per-resource permission. The three privileges are
**Write**, **Read Secrets**, and **Owner** — see those entries.

**Daemon** — A long-running service tracked by DOrc, attached to a
server and visible on its environments. The Monitor probes daemons
for health. See [Daemons](Daemons).

**Deploy account** — Older name for what this wiki now calls a
**Deployment identity** (see below).

**Deployment identity** — The Windows account (or credential) the
Runner or Terraform Runner uses to execute a deployment on target
servers, configured per prod/non-prod pair at the DOrc instance level.
See [Deployment Identities](Deployment-Identities).

**Deployment Request (or just *request*)** — One unit of work in
DOrc: project + environment + build + chosen components. Created on
`/deploy`, tracked on `/monitor-requests`. See
[Deploying a Build](Deploying-a-Build).

**Endur** — A third-party commodity-trading platform some DOrc
instances deploy. If your organisation doesn't use Endur, you can
ignore the Endur-specific properties and pages.

**Environment** — A named deployable target (`DEV01`, `PROD-EU`).
Has servers, databases, daemons, variables and an access list. See
[Environments](Environments).

**Generic Project Scripts** — The open-source library of ready-made
PowerShell scripts most projects' components point at, in
[`sefe/dorc-ps-scripts-generic`](https://github.com/sefe/dorc-ps-scripts-generic).
See [Generic Project Scripts](Generic-Project-Scripts).

**HA (High Availability)** — A DOrc setup with multiple Monitor
instances coordinating through Kafka-backed distributed locking (with
a single-replica database-poll fallback when Kafka isn't enabled). See
[Monitor High Availability](Monitor-High-Availability).

**Kafka** — Optional distributed-coordination and event-notification
platform. Backs Monitor HA locking and request-lifecycle/result
events. Not required for a single-Monitor DOrc instance. See
[Monitor High Availability](Monitor-High-Availability) and
[Integrations](Integrations).

**Make-Like-Prod (MLP)** — Deprecated brand for what is now
[Bundles](Bundles). Still seen in the API surface (`/MakeLikeProd`)
and older material.

**Monitor** — DOrc service that picks up queued deployment requests
and dispatches them to a Runner or Terraform Runner. Multiple
instances can run together in HA mode.

**OAuth** — DOrc's recommended authentication scheme for the Web UI,
API callers, and CLI tools. Windows authentication remains available
for legacy compatibility. See
[Authentication and API Clients](Authentication-and-API-Clients).

**Owner** — Per-environment privilege. Owners administer the
environment's access list and decide who can deploy and read
secrets. Min 1, max 2 per environment. (Also a per-project
privilege, with no two-owner cap on projects.)

**PowerUser** — Role granted via your directory (Entra / AD).
Allows creating projects, non-prod environments, daemons, scripts
and variable definitions, plus editing shared reference data. Does
not grant access to resources owned by others. See
[Roles & Access Control](Roles-%26-Access-Control).

**Project** — The DOrc-side definition of an application: links to
its Azure DevOps build pipelines, the component tree to deploy, and
its bundles for refreshing environments.

**Property** — Older name for a variable. You'll see both, especially
in the API and in the *Property Overrides* panel on `/deploy`.

**Property override** — A per-deployment-request value for a
variable, applied for that one run only. Doesn't change the
environment's stored value. Set on the `/deploy` page in the
*Property Overrides* panel.

**Read Secrets** — Per-environment privilege. Lets you see the
values of *secret*-flagged variables. Independent of *Write* and
*Owner* — you can have one without the others.

**Reference data** — DOrc's shared catalogues (variable definitions,
scripts, daemons, databases, servers, permissions). Edited globally
rather than per-environment.

**Request** — Short for *Deployment Request*.

**Runner** — DOrc agent service that runs PowerShell deployment
scripts on a node. Lives on each "DOrc deployment node".

**Secret variable** — A variable flagged secure on `/variables`. Its
value is masked unless you have **Read Secrets** on the environment
in question.

**SignalR** — The mechanism the API uses to push live deployment
status to the Web UI, so `/monitor-requests` updates without a page
refresh. See [Architecture](Architecture).

**SourceDatabase** — Per-project setting that tells DOrc which
production database to look at when listing data backups for a
bundle run.

**Terraform Runner** — DOrc agent that executes Terraform plans for
components configured as Terraform components, as an alternative to
the PowerShell-based Runner. See [Architecture](Architecture).

**Variable** — A named-value piece of configuration that scripts
read at deploy time. Defined globally on `/variables`; valued
per-environment on the env's *Variables* tab.

**Variable definition** — The name, secure flag, and array flag of a
variable. Created/edited on `/variables` by **PowerUsers**.

**Variable value** — The value a variable has on a specific
environment. Set by users with **Write** on the environment.

**Web UI** — The `dorc-web` website, served by the DOrc API.
Where users browse projects, environments, audit and run
deployments.

**Write** — Per-resource privilege (project or environment). Lets
you modify the resource and run deployments against it.

---

## Reading map

If you came across a term and want to dig deeper:

| Term you read about                | Best page                                                  |
| ---------------------------------- | ---------------------------------------------------------- |
| *Project*, *Component*             | [Projects and Components](Projects-and-Components)         |
| *Environment*, *Owner*             | [Environments](Environments)                               |
| *Variable*, *Property override*    | [Variables and Properties](Variables-and-Properties) · [Managing Variable Values](Managing-Variable-Values) |
| *$DbServer_…$*, *$ServerNames_…$*  | [Built-in Environment Properties](Built-in-Environment-Properties) |
| *Deploy*, *Request*                | [Deploying a Build](Deploying-a-Build)                     |
| *Bundle*                           | [Bundles](Bundles)                                          |
| *Admin*, *PowerUser*, *Read Secrets* | [Roles & Access Control](Roles-%26-Access-Control)      |
| *Audit*                            | [Audit & History](Audit-and-History)                       |
| *Daemon*                           | [Daemons](Daemons)                                          |
| *Deployment identity*, *CredSSP*   | [Deployment Identities](Deployment-Identities) · [Deployment Node Setup](Deployment-Node-Setup) |
| *Monitor*, *HA*, *Kafka*           | [Monitor High Availability](Monitor-High-Availability)     |
| *OAuth*, *bearer token*            | [Authentication and API Clients](Authentication-and-API-Clients) |
| *Terraform Runner*, *SignalR*      | [Architecture](Architecture)                                |
