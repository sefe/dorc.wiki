# Bundled Requests

A **bundle** is a named, ordered sequence of pre-recorded operations
that together rebuild or refresh an environment. Bundles are how
DOrc encodes the "do all of these things in this order against my
environment" workflow that teams used to keep in spreadsheets or
runbooks.

The most common use of a bundle is to refresh a non-production
environment from production — see
[Running a Bundle](Running-a-Bundle) for the click-path that runs
one. This page is about defining and editing the bundles
themselves.

> Older docs and the API surface still call this "Make-Like-Prod"
> (or "MLP"). The name you'll see on the website now is just
> "running a bundle".

## What's in a bundle

A bundle belongs to a project and consists of one or more **steps**,
each of which is one of:

| Step type             | What it does                                                                                |
| --------------------- | ------------------------------------------------------------------------------------------- |
| **Deployment step**   | A regular DOrc deployment request. Same shape as you'd build on `/deploy`: project + env (target supplied at run-time) + build + components + properties. *(internal: `JobRequest`)* |
| **Copy-builds step**  | Replays the *currently deployed* builds from a source environment into the target. Either component-by-component (specific component IDs) or every component the source has deployed. *(internal: `CopyEnvBuild`)* |

Each step has a **sequence** number. When the bundle runs, DOrc
processes steps in that order.

## The variables a running bundle sets

Before any step runs, DOrc sets these for use in step properties:

| Variable                    | Value                                                                  |
| --------------------------- | ---------------------------------------------------------------------- |
| `$TargetEnvironmentName$`   | The environment the bundle is being run against.                       |
| `$DataBackup$`              | The data-backup option chosen on the run dialog (e.g. `Live Snap`).    |
| `$CreatedByUserEmail$`      | Email of the user who triggered the run.                               |
| `$StartingRequestId$`       | The request ID of the bundle's first step. Available to step 2 onwards. |
| `$AllRequestIds$`           | Comma-separated list of *every* request ID the bundle produced. Populated only **after** every step has been queued (see below). |

DOrc only knows the full list of request IDs once every bundle step
has been queued. So `$AllRequestIds$` is empty for the first step
and complete by the last. Put any "tell me what just ran" step
(notification email, audit row) at the *end* of the bundle so its
value is filled in by the time that step runs.

Substitution applies to **deployment steps** only. Copy-builds
steps have no property list, so bundle variables are not subject to
substitution there.

Any extra **bundle properties** you supply on the run dialog are
also injected into the variable resolver before the steps run, so
deployment-step properties can refer to them as
`$YourPropertyName$`.

## Permissions

| Action                                | Who can do it                                                                |
| ------------------------------------- | ---------------------------------------------------------------------------- |
| Browse bundles for a project          | Any signed-in user.                                                          |
| Create or edit a bundle step          | **Write** on the project, or **Admin**.                                       |
| Delete a bundle step                  | Currently any signed-in user — see note below.                               |
| Run a bundle                          | **Owner** of the *target* environment, or **Admin**.                          |

Standard users can read; running and editing are gated.

> **Heads-up.** The delete endpoint is currently unguarded — any
> signed-in user can delete a bundle step. This is tracked as a code
> bug in
> [issue #665](https://github.com/sefe/dorc/issues/665) and will be
> tightened to match the create / edit guard. Until then, treat
> bundle definitions as something only trusted operators should
> touch.

## Where to find them

The project's **Bundles** page is the home for the bundles defined
on a project. To get there: open `/projects`, click your project,
then *Bundles* (the URL becomes `/project-envs/<projectId>/bundles`).
The page lets you:

- Add a step (job request or copy-env-build).
- Re-order steps with their sequence numbers.
- Edit a step's parameters.
- Delete a step.
- Trigger a run against an environment — see
  [Running a Bundle](Running-a-Bundle).

## Designing a bundle

A typical refresh-from-prod bundle looks like:

1. **Restore data.** A deployment-step targeting the project's
   database-restore component. Use `$DataBackup$` so the choice on
   the run dialog drives which snapshot is restored.
2. **Re-deploy the production builds.** A copy-builds step from the
   production / staging environment, replaying every component.
3. **Apply environment-specific config.** A deployment-step for the
   project's configuration component, so the rebuilt environment
   keeps its own credentials, URLs, etc. (rather than the
   production ones).
4. **Smoke test.** A deployment-step targeting the smoke-test
   component.
5. **Notify.** A deployment-step (or daemon-style job) that emails
   `$CreatedByUserEmail$` with the contents of `$AllRequestIds$`.

The order matters — DOrc executes steps in sequence, not in
parallel.

## Editing a bundle step

For a **deployment step** you set the same things you'd set on
`/deploy`:

- **Project** — usually the project that owns the bundle, but can be
  any project you can submit requests for at run time.
- **Build** — Azure DevOps build definition + build number to
  deploy. Use the latest if the bundle is "always run latest".
- **Components** — which components of the project run. Tick only
  the ones this step needs.
- **Properties** — per-step property overrides. Reference bundle
  variables here (`$DataBackup$`, `$TargetEnvironmentName$`, etc.).

For a **copy-builds step**:

- **Source environment** — where to copy *currently deployed* builds
  from.
- **Project** — which project's components to copy (must match the
  source environment's deployments).
- **Components** — leave empty to copy every component from the
  source, or pick specific ones.

## Common situations

- **"My step's `$AllRequestIds$` is empty."** It's running before
  the rest of the bundle has been queued. Move the step that uses
  `$AllRequestIds$` (notification, audit) to the end of the
  bundle so the full list is available when it runs.
- **"`$StartingRequestId$` is missing."** Step 1 didn't produce a
  request (e.g. its copy-builds step matched no components).
  Inspect step 1's logs.
- **"The copy-builds step deployed something I didn't expect."**
  Copy-builds replays whatever the *source* environment currently
  has deployed, not a fixed build. Check the source's *Components*
  tab before triggering.
- **"I want to skip a step at run-time."** Add a bundle property
  the step's component reads, and have the step's PowerShell `exit
  0` early when it's set. There is no built-in "skip step N" toggle
  on the run dialog.

## Related

- [Running a Bundle](Running-a-Bundle)
- [Environments](Environments)
- [Deploying a Build](Deploying-a-Build)
- [Audit & History](Audit-and-History) — bundle runs leave per-request audit trails.
- [Roles & Access Control](Roles-%26-Access-Control)
