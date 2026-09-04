# Development and Build

**Audience:** contributors building or modifying DOrc itself.

This page is a durable summary, not a second source of truth. The
canonical, always-current instructions are the repository
[`README.md`](https://github.com/sefe/dorc/blob/main/README.md) and
[`CONTRIBUTING.md`](https://github.com/sefe/dorc/blob/main/CONTRIBUTING.md)
on `main` — if this page and the README disagree, the README wins.

> **Known gap:** at the time of writing, the root README's stated
> Node/npm and WiX prerequisite versions are stale relative to the
> project manifests and the release workflow. This page follows the
> manifests and workflow files (below) until the README is corrected.

## Prerequisites

| Requirement                | Version                                              | Source |
| ---------------------------- | ------------------------------------------------------- | ------ |
| **.NET SDK**                | 8.0+                                                    | Core API, Monitor, Runner, Terraform Runner, Core, and CLI tool projects. |
| **.NET Framework Developer Pack** | 4.8                                              | Only needed for the legacy Windows-only runner components. |
| **Node.js**                 | 20 or later                                             | `src/dorc-web/package.json` `engines.node`. |
| **npm**                     | Compatible with Node 20 (bundled npm is sufficient)     | `src/dorc-web/package.json`. |
| **WiX Toolset**             | 6 (installed as a .NET tool: `wix` CLI)                 | `.github/workflows/release.yml` (`dotnet tool install --global wix --version 6.0.1`). Only needed to build the MSI installer. |
| **Java**                    | 17                                                       | Used by the release workflow for OpenAPI client generation tooling. |

A **complete** solution build (including the installer and legacy
Windows Framework components) is Windows-oriented, because of the .NET
Framework runner, WiX packaging, and SQL Server database project. The
web UI and the .NET 8 projects can be developed independently on any
platform Node and the .NET 8 SDK support.

## Web UI

```powershell
cd src\dorc-web
npm install
npm run build
npm run type-checking
npm run format
```

`npm run dev` starts a local dev server (default `http://localhost:8888`).

## .NET projects

The active release workflow restores the whole solution with
`dotnet restore` and a repository-provided NuGet config — every
project in the solution is SDK-style (`.csproj`/`.wixproj`/`.sqlproj`),
so there's no legacy `packages.config` project requiring `nuget
restore`. Use the same command locally, from the repository root:

```powershell
dotnet restore src\Dorc.sln --configfile pipelines\NuGet.config
cd src
dotnet build Dorc.Api\Dorc.Api.csproj --configuration Release
dotnet build Dorc.Monitor\Dorc.Monitor.csproj --configuration Release
dotnet build Dorc.Runner\Dorc.Runner.csproj --configuration Release
dotnet test Dorc.Core.Tests\Dorc.Core.Tests.csproj --configuration Release
```

Individual .NET 8 projects (`Dorc.Api`, `Dorc.Monitor`, `Dorc.Runner`,
`Dorc.Core`, the `Tools.*` CLI projects) build and test independently
in a few seconds each. Building the entire `Dorc.sln` (including
`Dorc.Database`, `Setup.Dorc`, `Setup.Acceptance`, and the .NET
Framework projects) requires Windows, Visual Studio / SQL Server Data
Tools, and the WiX toolchain.

## Generated API clients

DOrc does not hand-maintain HTTP client code — see
[Authentication and API Clients](Authentication-and-API-Clients) for
what's generated and why. Regenerate clients with:

```powershell
cd src\dorc-web
npm run api-gen              # regenerate both clients from the committed specs
npm run dorc-api-gen         # DOrc API TypeScript client
npm run ado-build-csharp-gen # Azure DevOps Build C# client
```

CI regenerates both clients on every build and fails if the committed
output differs from what the generator produces, so a spec change and
its generated client are always committed together. **Never hand-edit
a generated client file.**

## Release workflow overview

Releases are built and packaged by `.github/workflows/release.yml`
(build, test, package artefacts) and published by
`.github/workflows/release-publish.yml` (creates a GitHub Release with
the packaged zip attached). See
[Release and Upgrade Guide](Release-and-Upgrade-Guide) for what an
operator does with a released build.

## Related

- [`README.md`](https://github.com/sefe/dorc/blob/main/README.md)
- [`CONTRIBUTING.md`](https://github.com/sefe/dorc/blob/main/CONTRIBUTING.md)
- [Authentication and API Clients](Authentication-and-API-Clients)
- [Release and Upgrade Guide](Release-and-Upgrade-Guide)
- [Architecture](Architecture)
