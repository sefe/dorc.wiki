# PowerShell and CLI Tools

**Audience:** engineers automating DOrc from scripts, CI pipelines, or
the command line, instead of (or alongside) the Web UI.

DOrc ships a PowerShell module and several small command-line tools.
All of them call the DOrc REST API — see
[Authentication and API Clients](Authentication-and-API-Clients) for
how they authenticate.

> **Source of truth.** These tools live in the
> [`sefe/dorc`](https://github.com/sefe/dorc) repository under
> `src/Tools.DOrc.Cmdlet` and `src/Tools.*`. They're built and packaged
> by the repository's release workflow, but whether a given
> [GitHub Release](https://github.com/sefe/dorc/releases) has that
> package attached varies — see
> [Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29)
> for what to do if a release has no attached archive. This page is an
> index; see that page for the PowerShell module's day-to-day usage.

## DOrc.Cmdlet (PowerShell module)

The `DOrc.Cmdlet` module is DOrc's PowerShell automation surface. Its
primary job is bulk variable management (export/import as CSV); it
also provides interactive OAuth sign-in. See
[Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29)
for the full walkthrough. In brief:

| Cmdlet                          | Purpose                                                        |
| -------------------------------- | ---------------------------------------------------------------- |
| `Connect-DOrcIdentityServer`     | Interactive OAuth sign-in (Authorization Code + PKCE) via the system browser. |
| `Export-DOrcProperties`         | Export every variable + value on an environment to CSV.        |
| `Import-DOrcProperties`         | Apply variable definitions / values from a CSV.                |

## Command-line tools

These are small, purpose-built .NET 8 console applications rather than
a general-purpose CLI — each does one job and is meant to be invoked
from a script or pipeline step. All of them authenticate to the DOrc
API using an OAuth client-credentials grant (client ID/secret/scope
supplied via configuration, not command-line arguments).

| Tool                          | Purpose                                                                                          |
| ------------------------------ | ---------------------------------------------------------------------------------------------------- |
| **Tools.RequestCLI**           | Creates a DOrc deployment request from the command line and can optionally wait and report on its status — useful for triggering a deployment from an external pipeline. |
| **Tools.PropertyValueCreationCLI** | Reads a CSV of variable definitions and environment-scoped values and creates them via the API — a scripted alternative to `Import-DOrcProperties` for pipeline-driven setup. |
| **Tools.DeployCopyEnvBuildCLI**    | Creates deployment requests that copy the currently-deployed build of one environment's components into another (non-production) environment — the CLI equivalent of a bundle's copy-builds step. |
| **Tools.PostRestoreEndurCLI**      | Performs post-restore housekeeping for environments running the Endur trading platform (resetting restored configuration, application-server/database/user records) after a bundle-style refresh. Only relevant if your projects use Endur. |
| **Tools.EncryptionMigrationCLI**   | An operator-only maintenance utility for migrating how secure variable values are encrypted at rest. This is a database-level operational change, not a routine task — treat it like any other production data-migration tool: run it only as part of a planned maintenance change, following your organisation's change-control process, and consult the tool's own repository documentation rather than improvising arguments. |

Each tool's exact argument names are its source of truth — run it with
no arguments (or `--help` where supported) to see current usage, or
check the corresponding `Program.cs` in the repository.

## Related

- [Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29)
- [Authentication and API Clients](Authentication-and-API-Clients)
- [REST API Reference](REST-API-Reference)
- [Bundles](Bundles)
