# Deployment Node Setup

**Windows-only.** A *node* is a Windows host that runs the DOrc Runner
(or Terraform Runner) — a server that DOrc dispatches deployments to.
This page lists the generic software prerequisites for such a host.

It's primarily for whoever operates DOrc in your organisation, but
project teams may need to read it when they're adding a deployment
step that depends on a tool that isn't installed yet.

> **This page deliberately stops short of step-by-step security
> configuration** (credential delegation, local account rights,
> installer policy, and similar). Those are decisions for your own
> platform/security team, made against your organisation's actual
> security policy and threat model — not something a generic public
> Wiki page should hand out as copy/paste instructions. See
> [Deployment Identities](Deployment-Identities) for the
> least-privilege principles DOrc expects, and treat the specifics as
> release- and organisation-specific operator documentation.

## Required software

| Component                                  | Notes                                                                                                               |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| **A PowerShell module feed**               | Whatever NuGet/PowerShell module feed your organisation uses so scripts can install modules. Register it and set its trust level according to your own organisation's package-source security policy — don't apply a blanket trust setting without that review. |
| **Local rights for the deployment identity** | The configured deployment identities (non-prod and prod) need whatever local rights your projects' components actually require on this node — see [Deployment Identities](Deployment-Identities) for the least-privilege expectation. Don't default to local Administrator without checking what's actually needed. |
| **.NET Runtime**                           | `Microsoft.AspNetCore.App 8.0+`, `Microsoft.NETCore.App 8.0+`, `Microsoft.WindowsDesktop.App 8.0+`.                  |
| **.NET Framework**                         | 4.8 — only required for the **legacy** PowerShell-5.1 runner (see the compatibility section below). Reboot after install. |
| **AspNetCoreModuleV2**                     | Latest ASP.NET Core hosting bundle for IIS.                                                                         |
| **DOrcDeployModule**                       | Open-source PowerShell module: <https://github.com/sefe/DOrcDeployModule>. Published to the PowerShell Gallery.     |
| **SqlServer module**                       | `SqlServer 22+`.                                                                                                    |
| **dbatools**                               | Recent stable.                                                                                                      |
| **MDBC** (Mongo)                           | If your projects deploy MongoDB; required by `RestoreMongoDB.ps1`.                                                  |
| **SqlPackage**                             | Version 160+ for Azure SQL DACPAC support. Install the latest DAC Framework MSI.                                    |
| **URL Rewrite (IIS)**                      | If components manage IIS configuration.                                                                             |
| **MongoDB Database Tools**                 | `mongodump` / `mongorestore`, used by `RestoreMongoDB.ps1`.                                                         |
| **Visual Studio Build Tools / SSDT**       | Required when components run SSIS / SSAS deployments. SSMS 18 / 20 satisfies most SSAS deployment needs.            |
| **AzCopy**                                 | Used by `CopyArtifactsToStorageAccount.ps1`. The script can install it on demand.                                   |
| **Microsoft HPC Pack client components**   | Only if you deploy onto an HPC grid.                                                                                |
| **Microsoft Service Fabric SDK**           | Only if you deploy Service Fabric apps.                                                                             |
| **Active Batch v12 console**               | Only if you deploy Active Batch jobs.                                                                               |
| **SCCM console**                           | Only if you deploy via Microsoft Endpoint Configuration Manager.                                                    |
| **Openlink binaries**                      | Required for Endur deployments — install them as Endur clients are installed.                                       |

## Credential delegation (double-hop)

Some deployment steps open a remote PowerShell session from the node
onto a target server, which in turn needs to authenticate onward to a
third system (the classic Kerberos/WinRM "double-hop" problem). If you
hit "Access is denied" specifically when one step calls into another
server, this is the usual cause.

**This page does not publish specific delegation settings.** Broad,
wildcard-scoped credential delegation is a real lateral-movement risk
if misconfigured, and the right scope depends entirely on your
network layout and security posture. Work with your platform/security
team to configure the narrowest delegation that satisfies your actual
double-hop paths (for example, scoped to the specific target hosts a
node needs to delegate to, not a wildcard), following your
organisation's standard change process for credential-delegation
changes.

## Installer policy

If a deployment step installs software (an MSI, for example) and
fails with a Windows Installer or software-restriction policy error,
that is very likely intentional platform hardening, not a DOrc-side
problem to route around. **This page does not publish instructions
for relaxing Windows Installer or Software Restriction Policy
settings.** Work with your platform/security team to add an
appropriately scoped, reviewed exception if this node genuinely needs
to run installers as part of deployments — don't broadly disable the
policy.

## init-env (legacy compatibility)

**Legacy.** Older deployments rely on an `init-env.ps1` shim in
`C:\Windows\System32\WindowsPowerShell\v1.0` to bootstrap shared
functions. New work should not depend on it; `DOrcDeployModule` covers
the same ground. The shim is still installed where it exists so
existing deployments don't break, but it should be treated as a
compatibility artefact, not a pattern to extend.

## Validating a node

Once configured, the easiest way to validate a node is to:

1. Add it to the appropriate environment on `/environments` →
   *Servers* tab.
2. Deploy a small project that uses `CheckIfServerIsLive.ps1` and a
   trivial component.
3. Watch `/monitor-requests` — the request should land on the new
   node and the deployment should complete.

If anything fails, the per-component log on `/monitor-requests` will
tell you which prerequisite is missing — treat that as the starting
point for diagnosis rather than testing local rights or credentials
directly on the box.

## Related

- [Deployment Identities](Deployment-Identities)
- [Installation and Configuration](Installation-and-Configuration)
- [Generic Project Scripts](Generic-Project-Scripts)
- [Troubleshooting Deployments](Troubleshooting-Deployments)
