# Release and Upgrade Guide

**Audience:** operators upgrading an existing DOrc instance to a newer
release.

This page covers the mechanics of applying a release. For finding out
*what* changed in a release, see [Release Notes](Release-Notes); for
what's planned, see [Roadmap](Roadmap).

> **Source of truth.** Release packaging is defined in
> `.github/workflows/release.yml` (build and package) and
> `.github/workflows/release-publish.yml` (publish to GitHub Releases).

## What's in a release

The release workflow builds and packages a zip containing:

- **MSI installers** for the API/Web UI, Monitor, and related Windows
  services.
- **Database files** — a SQL Server DACPAC (and any accompanying
  `.sql` scripts) describing the target schema for that release.
- **The `DOrc.Cmdlet` PowerShell module** (`.psd1`/`.psm1`/`.ps1`
  files) — see [PowerShell and CLI Tools](PowerShell-and-CLI-Tools).

Publishing that zip onto the matching
[GitHub Release](https://github.com/sefe/dorc/releases) is a separate,
manual workflow step from building it, and **not every tagged release
currently has the zip attached.** If the release you need has no
attached archive, ask whoever builds or operates your DOrc instance
for a copy of the artefact, or build the pieces yourself from source
— see [Development and Build](Development-and-Build).

## Database schema changes are not automatic

DOrc's database is a SQL Server Database Project that produces a
DACPAC; **the API and Monitor do not apply schema migrations at
startup.** Upgrading the schema is a deliberate operator step: publish
the release's DACPAC against your database (for example with
`SqlPackage.exe /Action:Publish`, or your existing schema-deployment
tooling) as part of the upgrade, before or as you roll out the new
service binaries. Coordinate this with whoever operates your DOrc
database — the practicalities of any DACPAC-driven schema change
(review, approval, rollback plan) are the same as for any other SQL
Server schema deployment.

## Suggested upgrade sequence

1. **Read the release notes** for the target version — see
   [Release Notes](Release-Notes) — and note anything called out as a
   breaking change.
2. **Back up the database** (or otherwise ensure you can restore
   it) before publishing the new DACPAC.
3. **Publish the DACPAC** for the target release against your
   database.
4. **Install the new MSI(s)** on each host running the API, Web UI, or
   Monitor.
5. **Update the `DOrc.Cmdlet` module** on any host or user profile
   that imports it, to match the new release.
6. **Smoke test** — a small deployment request is a reasonable
   end-to-end check that the API, Monitor, and a Runner are all
   working together.

## Multi-host and HA considerations

If you run multiple Monitor instances (see
[Monitor High Availability](Monitor-High-Availability)), plan the
rollout so you're not running meaningfully different Monitor versions
against the same database for longer than necessary — treat a version
upgrade as a coordinated change across all Monitor hosts, not a
rolling one, unless a specific release's notes say otherwise.

## Rolling back

Rolling back the service binaries to a previous MSI does not
automatically revert a schema change you've already published. If you
need to roll back after a schema change, you are responsible for
reverting the database to a compatible state yourself (for example
from the backup taken before the upgrade) — treat "can I roll back
safely" as a question to answer *before* publishing a schema change
in production, not after.

## Backward-compatibility expectations

**There is no published, automatically-verified compatibility policy
or semantic-versioning scheme for DOrc today** — see
[Release Notes](Release-Notes) for what that means in practice. In
particular:

- **REST API** — check the release notes and, ideally, the
  OpenAPI/Swagger document for both your current and target version
  before assuming request/response shapes are unchanged. See
  [REST API Reference](REST-API-Reference).
- **`DOrc.Cmdlet` module** — versioned from the same build number as
  the rest of the release, not independently — match the module to
  the DOrc release you're running rather than assuming cross-version
  compatibility.
- **Generic project scripts** — versioned in their own repository and
  consumed via `DOrcDeployModule`; they can update independently of
  DOrc, under that repository's own versioning practices. See
  [Generic Project Scripts](Generic-Project-Scripts).

Test upgrades against your own usage before rolling them out broadly.

## Related

- [Release Notes](Release-Notes)
- [Installation and Configuration](Installation-and-Configuration)
- [Monitor High Availability](Monitor-High-Availability)
- [Roadmap](Roadmap)
