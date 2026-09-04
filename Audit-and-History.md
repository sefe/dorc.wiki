# Audit & History

DOrc records most of what changes — variables, projects, environments,
scripts, daemons, deployments, and (for environments) access lists.
This page is the map of where to look when "something changed and I
need to know who and when" — and, just as important, the specific
things that currently are **not** captured, listed near the bottom.

There is no central monolith called "the audit log". Instead, DOrc
spreads audit across a handful of pages so each one is fast and
focused on the kind of thing you're investigating.

## Where to look, by what changed

| What you're looking for                                | Best place                                                                 |
| ------------------------------------------------------ | -------------------------------------------------------------------------- |
| A specific deployment — when, by whom, what happened.  | `/monitor-requests` → click the row.                                       |
| Why a variable's value changed.                        | `/variables/audit`, or the environment's *Variables* tab → variable's history. |
| What changed about a project (metadata, components).   | The *Audit* button on the project, which opens the per-project audit.       |
| What changed in a script's contents.                   | `/scripts/audit`, or the *History* control on the script row in `/scripts`. |
| What changed about a daemon definition.                | `/daemons/audit`, or the daemon's row in `/daemons`.                       |
| Who deployed how often, where, when.                   | `/about` analytics dashboards (deployments per project, environment usage, time patterns, user activity, durations). |
| What changed about an environment's access list (Owner/Write/Read Secrets grants). | The environment page's *History* tab.       |
| What changed about an *environment* (servers, databases, ownership). | The environment page's *History* tab.                        |
| Daemon observations / probe results over time.         | The *Daemons* tab on the environment surfaces the latest probe; longer history is exposed via the daemon-observations API. |

## What every audit row records

Across all the audit pages, the recorded fields are largely the same:

- **Who** — the user who made the change.
- **When** — server timestamp at the moment the change committed.
- **What** — the entity that changed (project name, environment
  name, variable name, etc.).
- **Old value** — the previous state (where applicable).
- **New value** — the state after the change.
- **Action** — `Created`, `Updated`, `Deleted`, sometimes `Granted` /
  `Revoked` for access changes.

Audit entries are never modified after they're written. Deletions
don't remove old audit rows — they add a new row recording the
delete.

## Read access

Anyone signed in can browse every audit page. There is no
"sensitive audit" — read access to history is universal even if
read access to a *secret variable's value* is not. The audit page
will show that a secret variable changed; it will not show the
before/after value to a user without **Read Secrets** on that
environment.

## A few common questions

### "Who changed this variable's value last?"

Filter `/variables/audit` to the variable name (and optionally the
environment). The most recent row is the last write.

### "When did this environment last get touched?"

Open the environment, *History* tab. It includes variable changes,
server attach/detach, database attach/detach, ownership changes, and
access-list changes for that environment.

### "Has this script's logic changed since the last successful
deployment?"

Open `/scripts/audit`, filter to the script name, and diff the most
recent change against the timestamp of the deployment that worked.
Each row includes the new contents.

### "Who keeps redeploying X every Sunday?"

Open `/about` and look at the analytics dashboards (user activity
and time patterns) — they show frequency / cadence by user and by
day of week.

### "How long do deployments take in environment Y?"

Same place — the `/about` analytics page has a duration view broken
down by environment.

## What audit does *not* capture

Read this before relying on audit for a complete picture of who
changed something:

- **Bundle definitions are not audited.** Creating, editing, or
  deleting a bundle step (`/BundledRequests`) does not write an audit
  row today. If you need to know who changed a bundle's steps, you
  currently have to ask, or check source-control-style records
  outside DOrc if your team keeps any.
- **Project-level access-control changes are not captured the same
  way environment ones are.** DOrc's access-control history mechanism
  only writes a history row when the secured object is an
  *environment*. Changing who has Write/Read Secrets/Owner on a
  *project* does not currently produce an equivalent audit entry.
- **Read events.** DOrc does not record who *viewed* a variable or
  ran a GET on the API. Only writes are audited, and only for the
  entities listed above.
- **Run-time logs.** The PowerShell/Terraform output of a deployment
  is on the per-deployment view in `/monitor-requests`, not on the
  audit pages.
- **Log shipping.** Deployment logs may also be forwarded to a
  central logging platform if your organisation has one configured.
  Use that for cross-deployment trend analysis.

If any of these gaps matter for a compliance or investigation need,
treat DOrc's audit pages as a strong but incomplete record, and
verify against the source code (or whoever operates your instance)
before relying on an absence of an audit row as evidence that nothing
changed.

## Common situations

- **"I see the change happened, but the *who* says `system`."** The
  change was made by an internal DOrc process (e.g. a bundle's
  housekeeping step), not a human. Look at the linked deployment
  request to identify the human who triggered it.
- **"The audit page is slow."** It's a wide grid over a lot of
  data. Filter aggressively (by entity name, environment, date) —
  the unfiltered query is the slowest path.
- **"The new value column shows `****`."** The audited entity is a
  secret and you don't have `Read Secrets` on the environment.
  Owners can grant it.

## Related

- [Roles & Access Control](Roles-%26-Access-Control)
- [Managing Variable Values](Managing-Variable-Values)
- [Why use DOrc](Why-use-DOrc) — the wider rationale for tracked
  changes.
