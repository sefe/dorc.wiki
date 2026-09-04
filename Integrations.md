# Integrations

**Audience:** operators and integrators who need an overview of what
DOrc talks to, and a pointer to the focused page for each one.

DOrc is built around one required integration (Azure DevOps, for most
projects) and several optional ones. This page is the index —
[Architecture](Architecture) has the overall data-flow picture.

## Azure DevOps

DOrc looks up build pipelines and downloads build artefacts from
Azure DevOps Server / Azure DevOps Services. Each project is linked to
one or more Azure DevOps projects via a build-name regex, and the
Terraform Runner can also pull Terraform source from an Azure DevOps
(or GitHub) build artefact. See
[Linking Azure DevOps Builds](Linking-Azure-DevOps-Builds) and
[Projects and Components](Projects-and-Components).

## SQL Server

The primary datastore for projects, environments, variables, requests,
audit, and access control. Required for every DOrc instance. See
[Installation and Configuration](Installation-and-Configuration).

## OpenSearch

Deployment run output is indexed into OpenSearch so it can be searched
and displayed on the Monitor Requests view. Required for every DOrc
instance.

## Kafka and Schema Registry (optional)

Kafka backs two independent, optional capabilities:

- **Distributed locking** for Monitor high availability — see
  [Monitor High Availability](Monitor-High-Availability).
- An **event-notification substrate** for request-lifecycle and
  result-status events, using Avro-encoded messages validated against
  a schema registry.

Neither is required for a single-Monitor installation; both are
disabled together via the Monitor and API's `Kafka.Enabled` setting.

## SignalR live updates

The API hosts a SignalR hub that pushes deployment status to the Web
UI in real time, so `/monitor-requests` updates without a page
refresh while connected. It can be self-hosted or backed by Azure
SignalR Service. **There is no client-side polling fallback:** if the
connection drops, the browser relies on SignalR's own automatic
reconnect, or on you refreshing the page, to see further updates. The
deployment itself keeps running and the API keeps recording its
progress regardless of the state of any one browser's connection.

## Secret provider (optional)

Configuration supports resolving secret values (for example
connection strings or client secrets) from an external secret manager
at runtime rather than storing them in plain configuration files. The
current implementation targets 1Password Connect; the abstraction is
designed to allow alternative providers. See
[Installation and Configuration](Installation-and-Configuration).

## PowerShell modules and CLI tools

DOrc ships a PowerShell module (`DOrc.Cmdlet`) and several small
command-line tools for scripted / pipeline automation, all built on
top of the same REST API used by the Web UI. See
[PowerShell and CLI Tools](PowerShell-and-CLI-Tools).

## Related

- [Architecture](Architecture)
- [Installation and Configuration](Installation-and-Configuration)
- [Authentication and API Clients](Authentication-and-API-Clients)
- [Monitor High Availability](Monitor-High-Availability)
