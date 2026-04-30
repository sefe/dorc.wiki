# Working on DOrc

This wiki is primarily for **users** of DOrc. If you're here to work
on DOrc itself — the API, the website, the Monitor, or the Runner —
the authoritative setup guide is the
[`README.md`](https://github.com/sefe/dorc/blob/master/README.md) in
the [`sefe/dorc`](https://github.com/sefe/dorc) repository. This
page is a signpost.

## Source code

- DOrc itself: <https://github.com/sefe/dorc>
- Generic deployment scripts: <https://github.com/sefe/dorc-ps-scripts-generic>
- Shared PowerShell helpers: <https://github.com/sefe/DOrcDeployModule>

## High-level shape

DOrc has four cooperating services and a database. See
[Architecture](Architecture) for an overview at the
deployment-engine level, or the README for the developer view.

## Build, run, contribute

All in the [README](https://github.com/sefe/dorc/blob/master/README.md):

- Prerequisites (.NET 8 SDK, .NET Framework 4.8 SDK, SQL Server,
  Node.js, WiX).
- `dotnet build Dorc.sln` plus `npm install && npm run build` in
  `src/dorc-web`.
- Running the API and the Web UI locally.
- Test setup (xUnit / NUnit / K6).

For contribution conventions and licensing, see `CONTRIBUTING.md` in
the repo.

For the *what* and *why* of DOrc, go back to [Home](Home).
