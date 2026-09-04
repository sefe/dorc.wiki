# Generic Project Scripts

DOrc ships a set of open-source PowerShell scripts that handle the
deployment tasks projects need most often: starting and stopping
services, copying artefacts, deploying DACPACs, restoring databases,
applying RabbitMQ topology, and so on. They are designed to be wired
into a project's component tree without modification — you point a
component at the script and let DOrc supply the variables.

The scripts live in their own GitHub repository:

> **`sefe/dorc-ps-scripts-generic`** — generic, reusable deployment
> entry points used by DOrc projects.

Each script depends on the open-source `DOrcDeployModule` for shared
functions (server lookups, retry logic, property validation):

> **`sefe/DOrcDeployModule`** — the function library every script
> imports.

## How they're meant to be used

The scripts are not stand-alone CLIs. They read **runtime properties**
that DOrc sets when the deployment runs — for example `EnvironmentName`,
`DropFolder`, the database lookups (`$DbServer_AppDB$`,
`$DbName_AppDB$`), and any per-component variables you've configured on
the component or environment. Each script validates the properties it
needs up front via `Test-RequiredProperties` and exits with a clear
error if anything is missing.

To wire one in:

1. Add (or pick) a component on your project's tree.
2. Set its *Script Path* to the script name (e.g. `ControlServices.ps1`).
3. Configure the component's properties or set environment variables
   that match the script's contract — see the catalogue below for
   what each script expects.
4. Deploy as normal from `/deploy`.

## Script catalogue

The "required properties" column lists the exact names the script
checks via `Test-RequiredProperties`. The script aborts if any are
missing, so they must all be set on the component, environment or
project before the script runs.

| Script                              | Purpose                                                                                  | Required properties                                                                                                                       |
| ----------------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `ApplyPermissions.ps1`              | Apply DB permissions to target databases based on DACPAC metadata.                       | `SQLPackagePath`, `DACPACPublishProfile`, `DACPACBlackList`, `DACPACEnvironmentPostSQL`, `DACPACRollbackMode`                             |
| `CheckIfServerIsLive.ps1`           | Pre-flight check that target servers are reachable before deployment.                    | `EnvMgtDBServer`, `EnvMgtDBName`, `DeploymentServiceAccount`, `DeploymentServiceAccountPassword`                                          |
| `ConfigureRabbitMQ.ps1`             | Create / validate exchanges, queues, and bindings via the RabbitMQ Management API.       | `DropFolder`, `RMQConfigFileName`, `RMQConfigUsername`, `RMQConfigPassword`, `RMQManagementApiUrl`                                        |
| `ControlServices.ps1`               | Start or stop services on a set of server types. *Optional:* `retryCount`, `retryTime` (default 10 each). | `action`, `serverTypes`, `services`                                                                                          |
| `ControlServicesStartupType.ps1`    | Set the Windows service startup type (Auto / Manual / Disabled) on target servers.       | `ServerTypes`, `Services`, `ServiceStartupType`                                                                                           |
| `CopyAndExtractArtifacts.ps1`       | Copy artefacts from `DropFolder` to one or more destinations and unzip them.             | `DropFolder`, `DeploymentServiceAccount`, `DeploymentServiceAccountPassword`, `DestinationToCopyPath`                                     |
| `CopyArtifactsToStorageAccount.ps1` | Push artefacts to an Azure file share via AzCopy + service principal.                    | `DropFolder`, `AzureStorageFileShareURI`, `AzCopyClientId`, `AzCopyClientSecret`, `AzCopyTenantId`, `DirectoryName`                       |
| `DeployDacpac.ps1`                  | Deploy a DACPAC to one or more on-prem SQL Server targets.                               | `SQLPackagePath`, `DACPACPublishProfile`, `DACPACBlackList`, `DACPACEnvironmentPostSQL`, `DACPACRollbackMode`                             |
| `DeployDacpacAzure.ps1`             | Deploy a DACPAC to Azure SQL using access-token auth.                                    | `SQLPackagePath`, `DACPACPublishProfile`, `DACPACBlackList`, `DACPACEnvironmentPostSQL`, `DACPACRollbackMode`                             |
| `DeployMSI.ps1`                     | Install / upgrade an MSI on target servers and validate the installed product names.     | `DropFolder`, `EnvMgtDBServer`, `EnvMgtDBName`, `msiName`, `productNames`, `DeploymentServiceAccount`, `DeploymentServiceAccountPassword` |
| `RestoreDatabase.ps1`               | Restore a SQL database between environments with safety checks.                          | `DropFolder`, `EnvMgtDBServer`, `EnvMgtDBName`, `RestoreMode`, `RestoreSource`, `dacpacName`, `DORC_RestoreDBExePath`, `DORC_DropDBExePath` |
| `RestoreMongoDB.ps1`                | Dump selected Mongo collections from a source and restore into the target DB.            | `MongoDB_Dump_Folder`, `EnvMgtDBServer`, `EnvMgtDBName`, `MongoDB_Source_Connection_String`, `MongoDB_Source_Database`, `MongoDB_Destination_Connection_String`, `MongoDB_Database_type`, `MongoDB_Collections` |
| `SnapRestoreDatabase.ps1`           | Snapshot-based SQL restore using the Pure storage toolkit (current versioned script).    | `DropFolder`, `EnvMgtDBServer`, `EnvMgtDBName`, `RestoreMode`, `RestoreSource`, `dacpacName`, `DBPermsOutput`                             |
| `SnapRestoreDatabase_V1.ps1`        | Legacy snapshot-restore flow kept for projects that haven't migrated.                    | `DropFolder`, `EnvMgtDBServer`, `EnvMgtDBName`, `RestoreMode`, `RestoreSource`, `dacpacName`, `DBPermsOutput`                             |
| `WindowsFeatures.ps1`               | Install Windows features on a set of target server types.                                | `DeploymentServiceAccount`, `DeploymentServiceAccountPassword`, `CoreCodeSxSFolder`, `BaseBuildFeatures`                                  |

## Common patterns

### Stopping a set of services on a group of servers

```powershell
$EnvironmentName = "TEST"
$action          = "stop"
$serverTypes     = "API;Worker"
$services        = "MyApiService;MyWorkerService"
$retryCount      = 10
$retryTime       = 15

.\ControlServices.ps1
```

### Copying and unzipping artefacts to multiple destinations

```powershell
$DropFolder            = "C:\Deploy\Drop"
$DestinationToCopyPath = "D:\Apps\SiteA;D:\Apps\SiteB"

.\CopyAndExtractArtifacts.ps1
```

### Deploying a DACPAC

```powershell
$DropFolder      = "C:\Deploy\Drop"
$dacpacName      = "MyDatabase.dacpac"
$SQLPackagePath  = "C:\Tools\SqlPackage\SqlPackage.exe"

.\DeployDacpac.ps1
```

In a real DOrc deployment you don't set those variables yourself in
PowerShell — DOrc sets them from the project / environment / component
configuration before calling the script.

## Prerequisites on the deployment node

Each DOrc Runner host needs the modules and tools the scripts call
into. The node configuration is covered in
[Deployment Node Setup](Deployment-Node-Setup). Highlights:

- PowerShell 5.1+ (and PowerShell 7+ for components that opt into it).
- The shared modules: `DOrcDeployModule`, `PureSSSToolkit`, `SqlServer`,
  `dbatools`, `MDBC`.
- External tools where used: `SqlPackage.exe`, `azcopy`, `mongodump` /
  `mongorestore`, RabbitMQ Management API access.

## Troubleshooting

- **"Required property X is not set".** The script's contract isn't
  being met. Check the component's property overrides and the
  environment's variables. Most failures are a missing
  `DropFolder`, server-type list, or DACPAC name.
- **Module import / install failure.** The deployment node can't reach
  the configured PowerShell module feed. Check the node's PSRepository
  registration and connectivity.
- **"Suspect no admin rights on …" from `ControlServices.ps1`.** The
  deployment identity isn't a local administrator on the target. See
  [Deployment Identities](Deployment-Identities).

## Contributing

The scripts repo accepts contributions. The conventions to follow are:

- Validate every required property up front with
  `Test-RequiredProperties` so deployments fail fast with a clear
  error.
- Keep the `try/catch` fail-fast pattern that surfaces errors to the
  Runner.
- Prefer idempotent operations (re-running a deployment should be
  safe).
- Write `Write-Host` / `Write-Output` messages a release manager
  reading the deployment log can act on.

When adding a new script, also extend the catalogue table above.

## Related

- [Projects and Components](Projects-and-Components)
- [Deployment Node Setup](Deployment-Node-Setup)
- [Deployment Identities](Deployment-Identities)

When adding a new script, also extend the catalogue table above.
