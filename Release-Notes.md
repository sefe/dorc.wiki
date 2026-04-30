# Release Notes

DOrc is shipped as a versioned MSI (or installation bundle) that
your platform team rolls out to your DOrc API, Web UI, Monitor and
Runner hosts. This page tells you how to find out what's running
right now and how to look up what changed between versions.

## What version am I on?

Open `/about` in the DOrc website. The page shows:

- The DOrc version installed.
- Build / commit information for that version.
- Component-level breakdowns (API, UI, Monitor, Runner) where they
  differ.
- The analytics dashboards (deployments per project / env, time
  patterns, durations, user activity) that double as a sanity check
  on which DOrc instance you're talking to.

If the site is unreachable, the same version string is in the
`appsettings.json` of the DOrc API service or in the installer
catalogue on the host.

## What changed in a release?

The authoritative changelog lives with the source:

- **GitHub releases.** Each tagged release on
  [`sefe/dorc`](https://github.com/sefe/dorc/releases) has its
  notes attached.
- **Repository commit log / pull-request titles** for finer-grained
  detail.
- **`docs/`** in the repo for any larger spec write-ups (e.g.
  `HIGH_AVAILABILITY.md`, `audit-pages/*`,
  `daemons-modernisation/*`, `monitor-robustness/*`). These are
  the design notes behind larger features.

We don't duplicate the GitHub release notes here — they go stale
quickly and the source of truth is one click away.

## What changed in *my* DOrc instance?

"Tagged on GitHub on this date" and "deployed onto your DOrc on this
date" can be different. To find out when a version landed in your
instance:

1. Open `/about` and note the current version.
2. Ask whoever runs DOrc when that version was deployed.
3. Compare with the [`sefe/dorc`](https://github.com/sefe/dorc/releases)
   release tag of the same version for the public release notes.

Most operations teams run a quick smoke after each rollout — that
deployment will appear on `/monitor-requests`, dated to the rollout
moment.

## Backwards-compatibility expectations

- **API.** New endpoints can appear; existing endpoints retain
  their request/response shape across patch and minor releases.
  Major releases may break.
- **PowerShell module (`DOrc.Cmdlet`).** Cmdlet names and parameter
  shapes are stable across minor releases. The module manifest
  versions independently of DOrc itself.
- **Generic project scripts.** Versioned in their own repo
  (`sefe/dorc-ps-scripts-generic`) and consumed via
  `DOrcDeployModule`. Updates can roll out independently of DOrc
  itself.
- **Database schema.** Each DOrc release applies its migrations on
  start-up. Rolling back a DOrc version *does not* automatically
  roll back the schema — coordinate with whoever operates DOrc.

## Where to subscribe

If you want to be told when a new DOrc release ships, the
recommended path is to **watch** the GitHub repo for releases:

- <https://github.com/sefe/dorc> → *Watch* → *Custom* → *Releases*

That's the most reliable signal; everything else (Slack, email,
dashboards) is downstream of that release event.

## Related

- [Architecture](Architecture)
- [Working on DOrc](Working-on-DOrc) — for contributors who want to
  *make* a release rather than consume one.
- [Roadmap](Roadmap) — what's coming next.
