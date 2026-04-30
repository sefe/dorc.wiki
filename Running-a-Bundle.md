# Running a Bundle

A **bundle** is a named, ordered sequence of pre-recorded operations
defined on a project. Running a bundle is a one-button workflow that
walks every step in the bundle against the non-production
environment you choose — typically restoring the production data
backup, replaying production builds, re-applying environment-
specific configuration, and notifying you when it's done.

It's how teams refresh DEV / UAT environments from PROD without
running through every step by hand.

> **You may have heard this called "Make-Like-Prod" or "MLP".** That
> was the original name; you'll still see it in the API surface
> (`/MakeLikeProd`) and on older docs. The current name is just
> "running a bundle".

## Click path

1. Open `/projects`, click the project you want to refresh, and pick
   the **Bundles** tab (URL becomes
   `/project-envs/<projectId>/bundles`).
2. Pick the **Bundle** you want to run.
3. Pick the **Target environment** (must be one you own, or you must
   be an Admin).
4. Pick the **Data backup** to restore from. The dropdown is
   populated from the project's *Source Database* — `Live Snap` is
   the most recent live snapshot; `Staging Snap: <id>` lists
   available staging snapshots.
5. Set any **bundle properties** the bundle exposes (skip step X,
   pin a specific build, etc.) and check the **Notify email** —
   pre-populated from your DOrc identity.
6. Click **Run Bundle**. DOrc returns immediately with a list of
   request IDs and queues the work.

## Permissions

| Action                                | Who can do it                                           |
| ------------------------------------- | ------------------------------------------------------- |
| Browse the available bundles          | Any signed-in user.                                     |
| Run a bundle                          | An **Owner** of the *target* environment, or an **Admin**. |
| Edit a bundle's contents              | Anyone with **Write** on the project that owns it.      |

Two hard guards you'll bump into:

- **The target must be non-production.** DOrc refuses to rebuild a
  production environment from another. Bundles only ever target
  non-prod.
- **You must be an Owner of the target.** Even an Admin of the
  source environment can't run a bundle onto an environment you
  don't own unless they're a DOrc Admin.

## Tracking progress

A bundle's steps are queued as ordinary deployment requests. After
clicking **Run Bundle**:

1. Open `/monitor-requests`.
2. Filter to the target environment.
3. Each step in the bundle is one row. They flip to *Running* and
   *Complete* in sequence.

The last step in many bundles is a notification component that
emails the address you supplied, so you don't need to sit on the
page.

## What happens to in-flight deployments

A bundle queues work just like manual deployment requests, sharing
the same Monitor / Runner pool:

- If the target environment is busy, the bundle's requests wait
  their turn — DOrc serialises requests per environment.
- Re-running a bundle while a previous run is still going simply
  queues the second batch behind the first. There is no automatic
  cancel.
- HA Monitor pairs (see
  [Monitor High Availability](Monitor-High-Availability)) split
  environments across instances; same-environment requests still
  serialise.

## Common situations

- **"You are not the owner of this environment."** Ask an existing
  owner, or an Admin.
- **"You cannot make a production environment like another
  production environment."** Target is flagged as production. By
  design.
- **The data backup dropdown is empty / says "no source database".**
  The project doesn't have a *Source Database* configured. Open the
  project's reference data and set it.
- **Run "completes" instantly but nothing seems to run.** Expected
  — DOrc queues the requests and returns. Look at
  `/monitor-requests` for the actual deployment progress.
- **`$AllRequestIds$` is empty in a notification step.** It's
  running before the back-fill — move the notification later in
  the bundle. Step ordering and substitution mechanics live on
  [Bundled Requests](Bundled-Requests).

## Related

- [Bundled Requests](Bundled-Requests) — defining the bundles, step
  types, and the variable-substitution mechanics.
- [Environments](Environments)
- [Roles & Access Control](Roles-%26-Access-Control)
- [Generic Project Scripts](Generic-Project-Scripts)
