# Frequently Asked Questions

Short answers, with pointers to the right page when you need more.

- [Permissions](#permissions)
- [Deployments](#deployments)
- [Variables](#variables)
- [Environments and projects](#environments-and-projects)
- [Audit and history](#audit-and-history)
- [DOrc.Cmdlet (PowerShell)](#dorccmdlet-powershell)
- [Operations](#operations)

## Permissions

### Why am I getting "access denied" when I try to deploy?

You don't have **Write** on the environment. Read access is open;
deploying is gated. Ask one of the environment's Owners (or an
Admin). After they grant access, sign out and back in so DOrc reads
the refreshed claims.

### Why can't I see the value of a secret variable?

Two privileges, separately granted: **Write** (or **Owner**) lets you edit the
environment and set secret variable values (write-without-read), while
**Read Secrets** lets you decrypt and reveal secret values. You can
hold one without the other. Ask an **Owner** of the environment (or an
**Admin**) to grant **Read Secrets**.

### Why can't I grant Read Secrets to someone else?

Only an **Owner** of the environment or an **Admin** can grant or revoke
**Read Secrets** on the environment's access list. Holding **Write**
(even if you also hold **Read Secrets** yourself) only lets you manage
**Write** entries.

### Why can't I remove the only Owner of an environment?

By design — every environment must have at least one Owner. Add the
new one first, then remove the old one. (There is no maximum cap on
the number of Owners, and AD/Entra groups can also be Owners.)

### Why is the *Add Project / Add Environment / New Variable* button missing?

For *Add Project* or *Add Environment*, you're not in the **PowerUser**
(or **Admin**) directory group. For *New Variable* on `/variables`, the
form is enabled if you are a **PowerUser**, an **Admin**, or have
**Write** / **Owner** access to at least one environment. Ask whoever administers DOrc
groups in your organisation.

### What's the difference between Admin and PowerUser?

PowerUser can create things and edit *shared reference data* (the
catalogues of variables, scripts, daemons). It does **not** grant
edit access to projects or environments owned by others — the
per-resource access list still applies. Admin bypasses every check.
See [Roles & Access Control](Roles-%26-Access-Control).

---

## Deployments

### Why is my deployment stuck on Pending?

The Monitor isn't picking it up. Possible causes: another
deployment is running against the same environment (DOrc
serialises per env); every Monitor is down; the HA coordination
layer is unreachable. See
[Troubleshooting Deployments](Troubleshooting-Deployments).

### Why is the build dropdown empty on `/deploy`?

The pipeline name doesn't match the project's *Build Definition
Regex*, or the pipeline isn't in one of the project's *Azure DevOps
Project(s)*, or there's no successful build yet. See
[Linking Azure DevOps Builds](Linking-Azure-DevOps-Builds).

### Why is my deployment failing with "Access is denied" on the target?

The deployment identity isn't authorised on the target server —
check its local rights and that its credential hasn't expired. See
[Deployment Identities](Deployment-Identities).

### Why does a script fail when one server tries to talk to another?

This is commonly a Windows authentication delegation ("double-hop")
problem. Do not enable broad credential delegation as a generic fix.
Work with the operators of your DOrc instance and your platform
security team to diagnose the authentication path and apply the
narrowest approved configuration. See
[Deployment Node Setup](Deployment-Node-Setup).

### My change to a variable didn't apply to a deployment that's already running. Why?

Variables are snapshotted into the request when it's created. New
requests use the updated value; in-flight ones keep what they had
when they were created.

### I deployed a build but the change isn't live. Why?

Open the request on `/monitor-requests` and look at the
per-component grid. The component you cared about may be
`Skipped`, `Disabled` on the project's component tree, or
`NonProdOnly` on a production environment.

### Can I cancel an in-flight deployment?

Not currently. Once a Runner has picked up the work, the
PowerShell runs through to completion (success or failure). Future
requests for the same env queue behind it.

### Can I run two deployments to the same environment in parallel?

No — DOrc serialises per environment by design. Different
environments can run in parallel.

---

## Variables

### How do I add a new variable for an environment?

Open the environment, *Variables* tab, type the variable name and
value, click *Add Variable Value*. The variable definition itself
must already exist on `/variables`. See
[Managing Variable Values](Managing-Variable-Values).

### How do I create a new variable definition?

`/variables` → *New Variable Name*. Requires PowerUser.

### Should I hard-code server names and database names in variables?

No. Use `$DbServer_<Type>$`, `$DbName_<Type>$`,
`$ServerNames_<ServerType>$` etc. so the values track environment
configuration changes automatically. See
[Built-in Environment Properties](Built-in-Environment-Properties).

### Can I override a variable for a single deployment?

Yes — the *Property Overrides* panel on `/deploy` applies for that
one request only. The environment's stored value is unchanged.

### How do I bulk-edit variables across an environment?

Use the DOrc.Cmdlet PowerShell module to export to CSV, edit, and
import. See
[Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29).

---

## Environments and projects

### How do I create a new environment?

`/environments` → *Add Environment*. Requires PowerUser for
non-prod, Admin for production.

### Can I clone an environment?

Yes — Admins, PowerUsers, and the source environment's Owner can
clone. Standard users cannot. See [Environments](Environments).

### How do I refresh DEV from PROD?

Run a bundle from the project's *Bundles* page. Requires you to be
an Owner of the target (non-prod) environment. See
[Bundles](Bundles).

### Can I rename a project?

Yes, with **Write** on the project (or Admin). The project name is
referenced from many places — bundles, deployments, audit — so the
rename is a regular write that propagates everywhere.

### Can I delete a project?

Yes, but DOrc rejects the delete if the project is still linked to
existing deployment requests. Either disassociate / clean up those
requests first, or leave the project in place.

### Why does my new environment show variables I never set?

It has a parent environment, and the variables inherit from there.
Override on the child if you need different values.

---

## Audit and history

### Where do I see who changed a variable's value?

`/variables/audit`, or the variable row on the environment's
*Variables* tab → its history. See [Audit & History](Audit-and-History).

### Where do I see why this script's behaviour changed?

`/scripts/audit` or the script's row on `/scripts`. Each row
includes the new contents.

### Where do I see who deployed how often?

`/about` analytics dashboards.

### Are deletes audited?

Yes. Deleting an entity adds a new audit row recording the delete;
the historical rows for that entity are preserved.

---

## DOrc.Cmdlet (PowerShell)

### Why do I get 401, or a sign-in failure, from a cmdlet call?

Your session token is missing, expired, or the module can't reach
your identity provider. `Export-DOrcProperties` and
`Import-DOrcProperties` call `Connect-DOrcIdentityServer -ApiUrl ...`
automatically if no token is set, which discovers your identity
provider from `<ApiUrl>/ApiConfig` and opens a browser sign-in window.
If sign-in succeeds but every subsequent call still fails, your
token's scope is most likely missing your DOrc instance's own API
scope — see
[Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29)
for the manual configuration sequence that fixes that.

### Can I use Windows Integrated auth instead of OAuth sign-in?

Not in the current version of the module — it authenticates via
OAuth (interactive Authorization Code + PKCE) only.

---

## Operations

### How do I find out which DOrc version is running?

`/about` currently redirects to the analytics dashboards rather than
showing a version string — see [Release Notes](Release-Notes) for
where version and release information actually lives today.

### What happens if a Monitor falls over mid-deployment?

Another Monitor takes over that environment's *queued* work in HA
setups — but the request that was actually in flight on the failed
Monitor is **cancelled**, not left to finish; DOrc does not
automatically resubmit it. See
[Monitor High Availability](Monitor-High-Availability) for exactly
when lock loss cancels a running deployment.

### Can I run multiple Monitors at once?

Yes, in HA mode, provided Kafka-backed distributed locking is enabled
and configured on every replica — it guarantees one Monitor per
environment at a time. See
[Monitor High Availability](Monitor-High-Availability).

### How do I rotate the deployment identity's password?

Update the corresponding configuration value on `/configuration`
(operator-only). Existing in-flight deployments finish on the old
credentials; new requests use the new ones. Coordinate the directory
password change so the two stay in sync. See
[Deployment Identities](Deployment-Identities).

---

## Where else to look

- [Glossary](Glossary) for terms.
- [Troubleshooting Deployments](Troubleshooting-Deployments) for
  symptom-by-symptom fixes.
- [Roles & Access Control](Roles-%26-Access-Control) for the full
  permission model.

If a question keeps coming up that isn't here, send it to whoever
maintains this wiki — short, organic FAQ entries are far more
useful than long page revisions.
