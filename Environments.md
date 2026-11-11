# Environments

An **environment** in DOrc is a named deployable target — a `DEV01`, a
`UAT-Trading`, a `PROD-EU`. Each one bundles together everything a
deployment needs to know about that target: the servers it lives on,
the databases it uses, the daemons running on it, the variables that
shape configuration, and the access list that says who can deploy to
it.

This page is the practical guide to environments: creating them,
populating them, cloning them, owning them, and decommissioning them.

## What an environment is made of

| Tab on the env page  | What it holds                                                                              |
| -------------------- | ------------------------------------------------------------------------------------------ |
| **Variables**        | Per-environment values for variables defined on `/variables`. See [Managing Variable Values](Managing-Variable-Values). |
| **Servers**          | Servers attached to the environment, each with a *type* (e.g. `WebServer`, `API`, `Worker`). Drives the `$ServerNames_<Type>$` and `$EnvironmentServers$` lookups. |
| **Databases**        | Database entries, each with a *type* (e.g. `AppDB`, `Reporting`). Drives the `$DbServer_<Type>$` and `$DbName_<Type>$` lookups. |
| **Daemons**          | Long-running services / daemons attached to servers in this environment. See [Daemons](Daemons). |
| **App Users**        | (Endur environments) Application users on the environment.                                 |
| **Tenants**          | Tenants (multi-tenant deployments).                                                        |
| **History**          | Audit history for everything that has changed about this environment.                      |
| **Components**       | Components currently deployed and what build / when they were last deployed.               |
| **Access**           | The access list — who has Write, Read Secrets, Owner.                                      |

## Production vs non-production

Every environment carries an `EnvironmentIsProd` flag set when it is
created. The flag controls which deployment identity the Runner uses
(see [Deployment Identities](Deployment-Identities)) and whether
**PowerUsers** can create / clone it. The flag is not changeable after
creation.

## Creating an environment

You'll need:

- **PowerUser** to create a non-production environment.
- **Admin** to create a production environment.

> **Standard users cannot create environments.** Ask a PowerUser or
> Admin if you need a new one.

Steps:

1. Open `/environments` and click *Add Environment*. (The button is
   hidden if you don't hold PowerUser or Admin.)
2. Set:
   - **Environment Name** — unique. Used everywhere.
   - **Is Production** — production environments are Admin-only.
   - **Owner** — yourself, by default. Required, must have at least
     one and at most two.
   - Optional: **Parent Environment** if this env inherits from
     another (variables roll up from the parent unless overridden).
3. Save. The environment appears in the grid immediately.

A freshly-created environment has no servers, no databases, no
variables. You'll typically want to:

- Attach servers on the *Servers* tab and set their types.
- Attach databases on the *Databases* tab and set their types.
- Add the variables the project needs values for, either by hand on
  the *Variables* tab or in bulk via
  [Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29).
- Adjust the access list on the *Access* tab so the right people can
  deploy to it.

## Cloning an environment

Cloning copies the source environment's entire shape — servers,
databases, daemons, variables — into a new environment with a new
name. Useful when you're standing up a near-identical environment.

Who can clone:

- **Admin** — any environment.
- **PowerUser** — any environment.
- **Owner of the source environment** — only their own.

Standard users cannot clone.

The *Clone Environment* button is hidden if you don't satisfy one of
those conditions. After cloning:

- Review variables that should differ between source and target
  (server names, paths, credentials). The
  [Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29)
  workflow is good for this.
- Review the access list. Cloning copies it, but the new environment
  may need different ownership.

## Adding and removing servers

On the **Servers** tab, *Attach Server* picks a server from the
catalogue on `/servers` and gives it a *Type*. The type is what your
variables reference (`$ServerNames_WebServer$`). DOrc does not
prescribe types — pick a name your project's scripts expect.

To remove a server from an environment, use the row's *Detach* action
on the same tab. The server itself stays in the catalogue and can be
attached to other environments.

## Adding and removing databases

Same pattern on the **Databases** tab. *Attach Database* picks an
entry from `/databases`, sets its *Type* on this environment, and
makes the lookups available (`$DbServer_<Type>$`, `$DbName_<Type>$`).

> Type names should be stable. Renaming a type breaks every variable
> that references it, on every environment that defines it. If you
> need to rename, plan the variable updates at the same time.

## Owners

Every environment has at least one **Owner** (with no maximum cap, and
support for AD/Entra group owners). Owners control the access list — who
else has Write, Read Secrets, or Owner — and approve who can deploy.
Ownership is set on the *Access* tab.

Rules:

- You cannot save an environment with zero Owners. Add the
  replacement first.
- Multiple users or AD/Entra groups can share Owner on an environment.
- Granting or revoking `Owner`, `Read Secrets`, or `Deny` on an
  environment requires being an **Owner** of that environment (or an
  **Admin**). Holding `Write` only allows managing `Write` entries.
- Every change to ownership / access is recorded in the environment's
  *History* tab.

See [Roles & Access Control](Roles-%26-Access-Control) for the full
rules and "I want to…" scenarios.

## Decommissioning an environment

When an environment is no longer needed:

1. Confirm no project's bundles or pipelines still target it.
2. (Optional but recommended) Export its variables to CSV via
   [Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29)
   for archival.
3. Detach servers and databases on the *Servers* and *Databases*
   tabs, so they're free for re-use.
4. Delete via the *Delete Environment* action on the env page —
   requires **Owner** of the environment or **Admin**.

DOrc retains the environment's deployment history for audit purposes
even after deletion.

## Common situations

- **"I can't see *Add Environment*."** You don't hold PowerUser or
  Admin. Ask whoever administers DOrc directory groups.
- **"I cloned and the new env has a service deployed it shouldn't have."**
  Cloning copies attachment data; nothing on the *Components* tab is
  re-deployed, but stale entries can mislead. Treat *Components* as
  "what the previous deployments left behind", not a live picture.
- **"My variable values cloned but they still point at the source's
  servers."** Expected. Review the variable values after cloning —
  literal server names and paths are the most common things to fix.
- **"Why does my environment show variables I never set?"** It has a
  parent environment, and those variables are inherited. Override on
  the child if needed.

## Related

- [Managing Variable Values](Managing-Variable-Values)
- [Built-in Environment Properties](Built-in-Environment-Properties)
- [Roles & Access Control](Roles-%26-Access-Control)
- [Audit & History](Audit-and-History)
- [Bundles](Bundles)
- [Daemons](Daemons)
