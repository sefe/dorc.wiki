# Release Notes

DOrc's release workflow builds and packages a zip of MSI installers,
database files, and the PowerShell module for each tagged version, and
publishing that zip to the matching
[GitHub Release](https://github.com/sefe/dorc/releases) is a separate,
manual step. **Whether a given release has that zip attached varies —
check the specific release you're after rather than assuming it's
there.** If it isn't, see
[Release and Upgrade Guide](Release-and-Upgrade-Guide) for what to do.
This page tells you how to find out what changed between versions;
for the mechanics of applying a release, see
[Release and Upgrade Guide](Release-and-Upgrade-Guide).

## What version am I on?

`/about` in the DOrc website currently redirects to the analytics
dashboards (`/analytics`) rather than showing an installed version or
build number. Until that changes, look for the version elsewhere:

- The installer catalogue / installed-application list on each host
  (API, Web UI, Monitor, Runner).
- The version embedded in the release artefact your platform team
  used for the rollout, if they've recorded which one.
- Ask whoever operates your DOrc instance, if neither of the above is
  accessible to you.

## What changed in a release?

The authoritative changelog lives with the source:

- **GitHub releases.** Each tagged release on
  [`sefe/dorc`](https://github.com/sefe/dorc/releases) has notes
  attached (generated from commit history), whether or not that
  release also has a downloadable build artefact.
- **Repository commit log / pull-request titles** for finer-grained
  detail.
- **`docs/`** in the repo for any larger spec write-ups (e.g.
  `HIGH_AVAILABILITY.md`, `audit-pages/*`,
  `daemons-modernisation/*`, `monitor-robustness/*`). These are
  the design notes behind larger features — treat older ones as
  historical design context rather than current behavior, and check
  them against the current source before relying on them.

We don't duplicate the GitHub release notes here — they go stale
quickly and the source of truth is one click away.

## What changed in *my* DOrc instance?

"Tagged on GitHub on this date" and "deployed onto your DOrc on this
date" can be different, and (per the above) the version currently
running may not be surfaced anywhere in the website. To find out:

1. Find the installed version from the host / installer catalogue, or
   ask whoever runs DOrc.
2. Compare with the [`sefe/dorc`](https://github.com/sefe/dorc/releases)
   release tag of the same version for the public release notes.

Most operations teams run a quick smoke after each rollout — that
deployment will appear on `/monitor-requests`, dated to the rollout
moment.

## Compatibility across releases

**There is currently no published, automatically-verified
compatibility policy or semantic-versioning scheme for DOrc.** Release
tags are date/build-derived (for example `v26.09.03.3135`), not
`major.minor.patch` numbers, so there's no version-number convention
to read compatibility expectations from. Concretely:

- **API.** There is no automated contract/compatibility test suite
  published alongside releases. Check the release notes for the
  specific version you're moving to, and confirm against Swagger for
  the version you're moving to before assuming an integration will
  keep working unchanged.
- **PowerShell module (`DOrc.Cmdlet`).** The module manifest version
  is generated from the same build number as the rest of the release
  — it is **not** independently versioned, and there's no separate
  compatibility guarantee for it either. Match the module to the
  DOrc release you're running.
- **Generic project scripts.** Versioned in their own repository
  (`sefe/dorc-ps-scripts-generic`) and consumed via
  `DOrcDeployModule`. They can update independently of DOrc, but that
  repository has its own (separate) versioning and compatibility
  practices — check there.
- **Database schema.** Schema changes ship as a DACPAC and are applied
  by an operator as a deliberate step during upgrade — DOrc does not
  auto-migrate the schema at startup. See
  [Release and Upgrade Guide](Release-and-Upgrade-Guide) for the
  upgrade sequence and rollback considerations.

Treat every upgrade as something to test against your own usage,
rather than relying on an assumed backward-compatibility guarantee.

## Where to subscribe

If you want to be told when a new DOrc release ships, the
recommended path is to **watch** the GitHub repo for releases:

- <https://github.com/sefe/dorc> → *Watch* → *Custom* → *Releases*

That's the most reliable signal; everything else (Slack, email,
dashboards) is downstream of that release event. Remember that a
release being tagged doesn't guarantee it has a downloadable build
artefact attached — see above.

## Related

- [Architecture](Architecture)
- [Release and Upgrade Guide](Release-and-Upgrade-Guide)
- [Working on DOrc](Working-on-DOrc) — for contributors who want to
  *make* a release rather than consume one.
- [Roadmap](Roadmap) — what's coming next.
