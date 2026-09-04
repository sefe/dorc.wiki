# Deployment Identities

**Audience:** users who need to understand why a deployment runs
under a particular identity on the target server, and operators
configuring one.

DOrc's Runner and Terraform Runner both execute a project's
components on a deployment node, but the work itself runs as a
configured **deployment identity** — a Windows account configured at
the DOrc instance level (not per environment or per project). Both the
PowerShell Runner and the Terraform Runner processes are launched
under the **same** configured identity for a given production/
non-production tier; there is no separate, Terraform-specific process
identity. This page explains the concept at a level that's safe to
publish; it deliberately does not describe any specific organisation's
account names, credential storage, or delegation setup.

## Why a separate identity at all

Scripts need to reach target servers, databases, and other systems to
do their job — start/stop services, deploy files, run SQL. DOrc runs
that work as a configured identity rather than as the signed-in user,
so that:

- The person clicking *Deploy* doesn't need standing access to every
  target server themselves.
- Target-system access is centrally configured and auditable, instead
  of depending on each engineer's personal permissions.
- Production and non-production deployments can use separately scoped
  identities.

## How it's configured, conceptually

A DOrc instance configures one Windows identity for non-production
deployments and one for production deployments. Which pair applies to
a given deployment is decided by the environment's production flag,
not by the project or by whether the component is PowerShell or
Terraform — **the Monitor launches both the Runner and the Terraform
Runner process under the same configured pair.** These are
**instance-wide configuration values** — see
[Installation and Configuration](Installation-and-Configuration) —
not something set per environment or per user.

**Terraform provider, Git, and artefact credentials are a separate
concern from the process identity above.** A Terraform component may
also need its own credentials to authenticate to a cloud provider
(for example, an Azure service principal), or to fetch its source
from Git or a build artefact feed. Those are configured for that
purpose specifically — they are not an alternative to, or a
replacement for, the Windows account the Terraform Runner process
itself runs as; both apply at once, for different parts of the work.

## Least-privilege expectations

The deployment identity should hold **only** the access it needs to do
the deployments your projects actually run — for example, enough
rights to install and control specific services, or specific database
permissions for a DACPAC deployment — rather than broad, standing
administrative rights across your estate. What exactly that means
depends on what your projects' components do; DOrc does not prescribe
it. If your organisation's deployments currently require broad local
administrator rights on every target, treat that as a case to review
and narrow over time, not as the intended end state.

## Safe credential storage

- Store the deployment identity's credential in a secret manager or
  your platform's credential store, not in plain configuration files
  or scripts.
- Rotate it the same way you would any other privileged account
  credential, coordinating the change with your DOrc configuration (a
  stale password causes deployments to start failing with an
  authentication error against target servers).
- Treat deployment logs and error messages as potentially containing
  identity-adjacent detail (usernames, hostnames) — apply the same
  handling you would to any operational log.

## Separation from DOrc sign-in authentication

The deployment identity is unrelated to how a *user* authenticates to
DOrc's UI or API — see
[Authentication and API Clients](Authentication-and-API-Clients) and
[Roles & Access Control](Roles-%26-Access-Control) for that. A user
with **Write** on an environment can trigger a deployment; the
deployment itself then runs under the environment's configured
deployment identity, not the user's own credentials.

## Where to go for platform-specific setup

Configuring account rights, delegation, and credential storage on
Windows is a platform administration topic, not a DOrc-specific one.
Use your platform's own documentation and your organisation's
credential-management standards rather than looking for step-by-step
instructions here — this page intentionally stops at the concept
level.

## Related

- [Deployment Node Setup](Deployment-Node-Setup)
- [Installation and Configuration](Installation-and-Configuration)
- [Roles & Access Control](Roles-%26-Access-Control)
- [Troubleshooting Deployments](Troubleshooting-Deployments)
