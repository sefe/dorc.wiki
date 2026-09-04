# Installation and Configuration

**Audience:** operators who are standing up or maintaining a DOrc
instance.

This page is a conceptual overview of what a DOrc installation
consists of and which configuration categories exist. It intentionally
does **not** include working connection strings, hostnames, secrets, or
any specific organisation's topology — those are always
deployment-specific and must never be copied from an example.

> **Source of truth.** Configuration shapes are defined in
> `src/Dorc.Api/appsettings.json`, `src/Dorc.Monitor/appsettings.json`,
> and the corresponding `IConfigurationSettings` implementations in
> `Dorc.Core`. Read the committed template files for the authoritative,
> current list of settings — this page summarizes their purpose, not
> their values.

## Supported platform

- The API, Monitor, Runner, and Terraform Runner target **.NET 8** and
  run as Windows services / IIS-hosted applications in a typical
  installation.
- Some legacy components still target **.NET Framework 4.8** for
  backward compatibility with older PowerShell-based runners.
- A full build and the MSI installer packaging are **Windows-oriented**
  (WiX Toolset, IIS hosting bundle, .NET Framework runner). Core .NET 8
  projects and the web UI can be developed on other platforms — see
  [Development and Build](Development-and-Build).
- Released artefacts (MSI installers, database scripts, and the
  PowerShell module) are packaged as a zip by the release workflow,
  but whether that zip is actually attached to a given
  [GitHub Release](https://github.com/sefe/dorc/releases) varies —
  see [Release and Upgrade Guide](Release-and-Upgrade-Guide) for
  current details and what to do if it's missing.

## Logical deployment layout

A DOrc installation is a set of independently deployable pieces (see
[Architecture](Architecture) for how they cooperate):

- one or more **API** instances (IIS or self-hosted Kestrel);
- the **Web UI** static assets, served by or alongside the API;
- one or more **Monitor** instances (single instance, or multiple for
  high availability — see [Monitor High Availability](Monitor-High-Availability));
- one or more **Runner** / **Terraform Runner** installations on each
  deployment node;
- a **SQL Server** database;
- an **OpenSearch** cluster or index for deployment logs.

## Required dependencies

| Dependency          | Purpose                                                                  |
| -------------------- | -------------------------------------------------------------------------- |
| **SQL Server**       | Primary data store for projects, environments, variables, requests, and audit. Connection configured via `ConnectionStrings:DOrcConnectionString`. |
| **OpenSearch**       | Stores and indexes deployment run output. Configured under `OpenSearchSettings` (connection URI, credentials, index name). |
| **An OAuth identity provider, or Windows authentication** | Authenticates users and API callers. See [Authentication and API Clients](Authentication-and-API-Clients). |

## Optional dependencies

| Dependency          | Purpose                                                                                 |
| -------------------- | ------------------------------------------------------------------------------------------ |
| **Kafka + Schema Registry** | Distributed locking for Monitor HA and an event-notification substrate. Configured under `Kafka` (bootstrap servers, auth mode, topics, schema registry). Omit or disable for a single-Monitor installation. |
| **Azure Blob Storage**      | Optional artefact storage for Terraform runs, configured under `AzureStorageAccount`. |
| **Azure SignalR Service**   | Offloads SignalR live-update delivery instead of self-hosting it, configured under `Azure:SignalR`. |
| **Secret provider**         | Configuration values can be resolved from an external secret manager rather than stored in plain configuration. The current implementation targets 1Password Connect (`OnePassword` configuration section); the interface is designed to allow other providers. |
| **OpenTelemetry**           | Optional OTLP exporter endpoint for tracing/metrics. |

## Configuration categories

Rather than a static list of settings (which drifts quickly), treat
each `appsettings.json` as organised into these categories, and consult
the committed template for exact keys and current defaults:

- **Connection strings** — SQL Server.
- **Authentication** — `AuthenticationScheme` (`OAuth`, `WinAuth`, or
  `OAuth+WinAuth`), OAuth authority/audience/scope, and directory role
  mapping (`Admin` / `PowerUser` group identifiers).
- **CORS** — `AllowedCORSLocations`, a comma-separated allow-list of
  origins permitted to call the API from a browser.
- **OpenSearch** — connection URI and credentials for deployment log
  storage/search.
- **Kafka** — bootstrap servers, authentication mode, topic names, and
  schema registry, all optional.
- **SignalR** — whether to use Azure SignalR Service or a self-hosted
  hub.
- **Azure DevOps** — organisation URL and any service credentials
  needed to query build pipelines and artefacts.
- **Secret provider** — how the API resolves secret configuration
  values at runtime.

Use placeholders like `https://identity.example.com`,
`sql.example.com`, `kafka.example.com`, and `TestEnvironment` when
documenting your own instance's configuration internally — never
publish real values here.

## Windows / IIS / service prerequisites (generic)

At a generic level, a Windows host running the API needs the ASP.NET
Core Hosting Bundle matching .NET 8 and IIS with the ASP.NET Core
Module (`AspNetCoreModuleV2`). A host running the Monitor or Runner
needs the matching .NET 8 runtime (and .NET Framework 4.8 if it must
also run legacy components). Deployment nodes running the Runner have
additional prerequisites — see
[Deployment Node Setup](Deployment-Node-Setup).

## Configuration precedence

**This does not follow standard ASP.NET Core precedence for most
settings — read this before assuming an environment variable or
command-line override will take effect.**

The API and Monitor each build their own dedicated configuration root
at startup from exactly `appsettings.json` and `loggerSettings.json`
— nothing else. Most settings (`AppSettings`, `ConnectionStrings`,
OAuth/CORS configuration, and equivalents) are read from that
dedicated root, which means **environment variables and command-line
arguments have no effect on them** — only the values actually present
in those two JSON files matter, layered with any
environment-specific override file you've arranged yourself outside
of what the host wires up automatically.

The one documented exception is Kafka: both hosts explicitly use the
standard ASP.NET Core / Generic Host configuration (`builder.Configuration`)
for the Kafka enable/fallback gate and for wiring the Kafka client, and
the API additionally uses it for its rate-limiting options — these
specific settings **do** honor environment-variable and command-line
overrides, and the code comments explain this was a deliberate choice
so Kafka settings could be overridden (for example via container
secrets) without rebuilding `appsettings.json`.

In practice: change most settings by editing `appsettings.json` (or
your deployment pipeline's templated equivalent) directly; Kafka
settings can additionally be overridden via environment variables or
command-line arguments if your deployment mechanism prefers that.
When in doubt about a specific setting, that's a question for whoever
built or operates your DOrc instance, or for the relevant `Program.cs`
on `main`.

## Explicit caution

Every value in this page's examples is a placeholder. Do not copy
`https://identity.example.com`, `sql.example.com`, or any other example
into a real configuration file — every DOrc instance's actual values
are specific to that deployment and must be sourced from whoever
operates it, not from this wiki.

## Related

- [Architecture](Architecture)
- [Authentication and API Clients](Authentication-and-API-Clients)
- [Integrations](Integrations)
- [Deployment Node Setup](Deployment-Node-Setup)
- [Monitor High Availability](Monitor-High-Availability)
- [Release and Upgrade Guide](Release-and-Upgrade-Guide)
