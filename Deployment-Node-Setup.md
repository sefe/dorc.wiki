# Deployment Node Setup

A *node* is a host that runs the DOrc Runner — i.e. a server that
DOrc dispatches deployments to. This page lists what to install on a
node so that the deploy account can do its job, and what local Group
Policy needs to be in place for credential delegation.

It's primarily for whoever operates DOrc in your organisation, but
project teams may need to read it when they're adding a deployment
step that depends on a tool that isn't installed yet.

## Required software

| Component                                  | Notes                                                                                                               |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| **Internal PowerShell repo**               | Register your organisation's NuGet/PowerShell feed so scripts can install modules. Example: `Register-PSRepository -Name "PowerShellModules" -SourceLocation "https://YourPackagesManagerLink:8143/nuget/PowerShellModules/" -InstallationPolicy Trusted`. |
| **Local administrators**                   | Add the deploy accounts (non-prod and prod) to the node's local Administrators group. Apply the privileges in [Deploy Account](Deploy-Account). |
| **.NET Runtime**                           | `Microsoft.AspNetCore.App 8.0+`, `Microsoft.NETCore.App 8.0+`, `Microsoft.WindowsDesktop.App 8.0+`.                  |
| **.NET Framework**                         | 4.8 (required by the legacy PowerShell-5.1 runner). Reboot after install.                                           |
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

## CredSSP / credential delegation

DOrc invokes PowerShell that in turn opens remote PowerShell sessions
to target servers (the classic double-hop). On every DOrc node, set
the following Group Policy and reboot:

`Computer Configuration → Administrative Templates → System →
Credentials Delegation`

1. **Allow delegating fresh credentials** — add `wsman/*` and
   `wsman/*.<your.domain>`.

   ![image](https://github.com/user-attachments/assets/ad686098-16bc-4081-9ecd-33e6ce917b1f)

2. **Allow delegating fresh credentials with NTLM-only server
   authentication** — add `wsman/*.<your.domain>`.

   ![image](https://github.com/user-attachments/assets/e6e80405-c455-46d4-b6f6-153a93fd7076)

Without this, deployments that hop from the node to a target server
and on to a third box (typical for SQL through a jump host) fail with
"Access is denied".

## Optional Group Policy for installers

If your deployments install MSIs and you hit *"the system administrator
has set policies to prevent this installation"*, configure:

1. Local Group Policy → Computer Configuration → Administrative
   Templates → Windows Components → Windows Installer → set
   *Disable Windows Installer* to **Never**.
2. Local Group Policy → Computer Configuration → Windows Settings →
   Security Settings → Software Restriction Policies → New Software
   Restriction Policies → set *Enforcement* to apply to **all users
   except local administrators**.

## init-env (legacy)

Older deployments rely on an `init-env.ps1` shim in
`C:\Windows\System32\WindowsPowerShell\v1.0` to bootstrap shared
functions. New work should not depend on it; `DOrcDeployModule`
covers the same ground. The shim is still installed where it exists
so existing deployments don't break.

## Validating a node

Once configured, the easiest way to validate a node is to:

1. Add it to the appropriate environment on `/environments` →
   *Servers* tab.
2. Deploy a small project that uses `CheckIfServerIsLive.ps1` and a
   trivial component.
3. Watch `/monitor-requests` — the request should land on the new node,
   the script should pass the local admin / CredSSP checks, and the
   deployment should complete.

If anything fails, the per-component log on `/monitor-requests` will
tell you which prerequisite is missing.
