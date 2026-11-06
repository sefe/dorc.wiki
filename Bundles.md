# Bundles

**Audience:** users refreshing a non-production environment from
production (or another environment), and anyone defining a bundle for
their project.

A **bundle** is a named, ordered sequence of pre-recorded operations,
defined on a project, that together rebuild or refresh a target
environment — typically restoring a production data backup, replaying
production builds, re-applying environment-specific configuration, and
notifying someone when it's done. It's how teams refresh DEV/UAT-style
environments from PROD without running through every step by hand.

> **You may have heard this called "Make-Like-Prod" or "MLP".** That
> was the original name; you'll still see it in the API surface
> (`/MakeLikeProd`) and in some older material. The current name is
> just "a bundle".
>
> **Looking for `bundle.json` build bundles?** If your CI pipeline
> publishes a `bundle.json` artifact that maps components to individual
> component builds (e.g. `MyApp.Bundle`), that is a **Build Bundle**
> deployed via the standard `/deploy` screen (and supported for both
> non-prod and prod). See
> [Deploying a Build — Deploying a Build Bundle (`bundle.json`)](Deploying-a-Build#deploying-a-build-bundle-bundlejson).

This page combines what used to be split across "Running a Bundle" and
"Bundled Requests" — defining, running, and tracking a bundle.

## What's in a bundle

A bundle belongs to a project and consists of one or more **steps**,
run in sequence order:

| Step type            | What it does                                                                                   |
| ---------------------- | -------------------------------------------------------------------------------------------------- |
| **Deployment step**   | An ordinary DOrc deployment request: project + target environment (supplied at run time) + build + components + properties. |
| **Copy-builds step**  | Replays the *currently deployed* builds from a source environment into the target — either specific components or every component the source has deployed. |

## The variables a running bundle sets

Before any step runs, DOrc makes these available for use in step
properties:

| Variable                    | Value                                                                  |
| ---------------------------- | --------------------------------------------------------------------- |
| `$TargetEnvironmentName$`   | The environment the bundle is being run against.                       |
| `$DataBackup$`              | The data-backup option chosen on the run dialog (e.g. `Live Snap`).    |
| `$CreatedByUserEmail$`      | Email of the user who triggered the run.                               |
| `$StartingRequestId$`       | The request ID of the bundle's first step. Available to step 2 onwards. |
| `$AllRequestIds$`           | Comma-separated list of *every* request ID the bundle produced. Only populated **after** every step has been queued — put any step that uses it (notification, audit) last. |

Substitution applies to **deployment steps** only — copy-builds steps
have no property list. Any extra **bundle properties** supplied on the
run dialog are also injected, so deployment-step properties can refer
to them as `$YourPropertyName$`.

## Designing a bundle

A typical refresh-from-prod bundle looks like:

1. **Restore data** — a deployment step targeting the project's
   database-restore component, using `$DataBackup$` so the choice on
   the run dialog drives which snapshot is restored.
2. **Re-deploy the production builds** — a copy-builds step from the
   source environment, replaying every component (or a chosen subset).
3. **Apply environment-specific config** — a deployment step for the
   project's configuration component, so the rebuilt environment keeps
   its own settings rather than the source's.
4. **Smoke test** — a deployment step targeting a smoke-test component.
5. **Notify** — a deployment step that emails `$CreatedByUserEmail$`
   with the contents of `$AllRequestIds$`, placed last so the list is
   complete.

The order matters — DOrc executes steps in sequence, never in
parallel.

## Editing a bundle's steps

Open `/projects`, click your project, then its **Bundles** tab (URL
becomes `/project-envs/<projectId>/bundles`). From there you can add,
re-order, edit, and delete steps.

For a **deployment step**, set the same things you'd set on `/deploy`:
project, build, components, and property overrides (which can
reference the bundle variables above). For a **copy-builds step**, set
the source environment, the project whose components to copy, and
optionally a specific component subset (leave empty to copy
everything the source has deployed).

## Running a bundle

1. Open the project's **Bundles** tab.
2. Pick the **Bundle** to run and the **Target environment** (you must
   own it, or be an Admin).
3. Pick the **Data backup** to restore from — populated from the
   project's configured source database.
4. Set any bundle properties the bundle exposes, and check the
   **Notify email** (pre-populated from your identity).
5. Click **Run Bundle**. DOrc returns immediately with the queued
   request IDs; the steps themselves run asynchronously.

### Permissions

| Action                                | Who can do it                                                    |
| ---------------------------------------|--------------------------------------------------------------------|
| Browse bundles for a project          | Any signed-in user.                                              |
| Create or edit a bundle step          | **Write** on the project, or **Admin**.                          |
| Run a bundle                          | An **Owner** of the *target* environment, or **Admin**.          |

Two hard guards:

- **The target must be non-production.** DOrc refuses to rebuild a
  production environment from another via a bundle.
- **You must be an Owner of the target** — being an Admin of the
  *source* environment doesn't help unless you also hold the DOrc
  `Admin` role.

See [Roles & Access Control](Roles-%26-Access-Control).

## Tracking progress

A bundle's steps are queued as ordinary deployment requests, sharing
the same Monitor / Runner pool as manual deployments:

1. Open `/monitor-requests` and filter to the target environment.
2. Each step is one row, moving through *Pending* → *Running* →
   *Complete* in sequence.
3. If the target environment is busy, the bundle's requests wait their
   turn — DOrc serialises requests per environment (see
   [Monitor High Availability](Monitor-High-Availability)).
4. Re-running a bundle while a previous run is still going queues the
   second batch behind the first; there is no automatic cancel.

## Common situations

- **"You are not the owner of this environment."** Ask an existing
  owner, or an Admin.
- **"You cannot make a production environment like another production
  environment."** The target is flagged as production — bundles only
  ever target non-production.
- **The data backup dropdown is empty.** The project doesn't have a
  source database configured for backups; set it on the project's
  reference data.
- **Run "completes" instantly but nothing seems to run.** Expected —
  DOrc queues the requests and returns immediately. Watch
  `/monitor-requests` for actual progress.
- **`$AllRequestIds$` is empty in a notification step.** It's running
  before every step has been queued — move it to the end of the
  bundle.
- **`$StartingRequestId$` is missing.** Step 1 didn't produce a
  request (for example, its copy-builds step matched no components) —
  inspect step 1's logs.
- **"I want to skip a step at run-time."** Add a bundle property the
  step's component reads, and have the step exit early when it's set.
  There is no built-in "skip step N" toggle on the run dialog.

## Related

- [Environments](Environments)
- [Deploying a Build](Deploying-a-Build)
- [Projects and Components](Projects-and-Components)
- [Audit & History](Audit-and-History) — bundle *runs* leave per-request audit trails (each step is an ordinary deployment request); editing a bundle's own step definitions is not currently audited.
- [Roles & Access Control](Roles-%26-Access-Control)
