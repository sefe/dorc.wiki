# Built-in Environment Properties

DOrc resolves a small set of **built-in properties** at deploy time.
You can use them anywhere a variable value is expected (variable values
on the environment, per-request property overrides, deployment script
arguments) and DOrc will substitute the value that's correct for the
current deployment.

These are the properties that are always available without you having
to define them. They sit alongside any custom variables you create on
`/variables`.

## How to reference a property

Wrap the name in `$…$`:

```
$EnvironmentName$
$DbServer_AppDB$
$ServerNames_WebServer$
```

Lookups whose name ends with an underscore (`DbServer_`, `DbName_`,
`ServerNames_`) take a *type* suffix that you fill in. For example, an
environment with a database of type `AppDB` exposes
`$DbServer_AppDB$` and `$DbName_AppDB$`.

> Spaces in a type are replaced with underscores in the lookup. Type
> `App DB` becomes `$DbServer_App_DB$`.

## Built-in properties

### Deployment context

| Property              | Resolves to                                                          |
| --------------------- | -------------------------------------------------------------------- |
| `$EnvironmentName$`   | The full name of the environment being deployed to.                  |
| `$EnvironmentShortName$` | The short / code name of the environment.                         |
| `$BuildNumber$`       | The Azure DevOps build number for this deployment.                   |
| `$DropFolder$`        | The path the Runner has copied the build artefacts into.             |
| `$ScriptRoot$`        | The path the Runner has copied the deployment scripts into.          |
| `$DeploymentLogDir$`  | The directory the Runner is writing logs to for this deployment.     |
| `$EnvOwner$`          | The current owner(s) of the environment.                             |
| `$EnvOwnerEmails$`    | Email addresses of the environment owners (semicolon-separated).     |
| `$RefDataApiUrl$`     | URL of the DOrc reference-data API (useful for scripts calling back). |

### Servers

| Property                          | Resolves to                                                       |
| --------------------------------- | ----------------------------------------------------------------- |
| `$AllServers$`                    | Names of every server attached to the current environment (string array). Despite the name, this is environment-scoped, not the global server catalogue. Use `$EnvironmentServers$` if you need the richer object form. |
| `$EnvironmentServers$`            | Every server on the current environment as objects (name, OS, application tags, attached daemons). |
| `$ServerNames_<ServerType>$`      | Servers of a given type on the current environment, semicolon-separated (e.g. `$ServerNames_WebServer$`). |

### Databases

| Property                          | Resolves to                                                       |
| --------------------------------- | ----------------------------------------------------------------- |
| `$DbServer_<Type>$`               | The SQL instance hosting the database of that type on this env.   |
| `$DbName_<Type>$`                 | The database name for that type on this env.                      |
| `$DatabasePermissions$`           | The list of database permissions configured on the environment.   |

The available types are whatever your environment defines on its
**Databases** tab — for example `AppDB`, `Reporting`, `Audit`. New
types appear as soon as you attach a database with that type.

### Endur (skip if you don't use Endur)

These only apply to environments that deploy the Endur trading
platform (see [Glossary](Glossary)). Ignore the section otherwise.

| Property                          | Resolves to                                                       |
| --------------------------------- | ----------------------------------------------------------------- |
| `$EndurFileShare$`                | UNC path to the Endur file share for this environment.            |
| `$EndurConfigurationFile$`        | Path to the Endur configuration file.                             |
| `$EndurDatabaseName$`             | Endur database name.                                              |
| `$EndurDatabaseServer$`           | Endur database server.                                            |

### Reporting / SSIS / external

| Property                          | Resolves to                                                       |
| --------------------------------- | ----------------------------------------------------------------- |
| `$ReportingDatabaseName$`         | Reporting database for the env. Populated only when the env has a database of type `Endur Reporting` attached. |
| `$ReportingDatabaseServer$`       | Reporting database server. Same prerequisite.                     |
| `$SsisPackageServer$`             | SSIS server for the env. Same prerequisite (resolves to the Reporting database's server). |
| `$ExternalDatabaseName$` / `$ExternalDatabaseServer$` | External database fields. Populated only when the env has a database of type `Endur External` attached. |

## Why use built-ins instead of typing values

These lookups are why DOrc deployments survive change without manual
edits:

- A database is moved from `SQL01` to `SQL02`. Update the *Databases*
  tab on the env and every variable using `$DbServer_AppDB$` reflects
  it. No find-and-replace across hundreds of variables.
- A bundle re-points an environment at a new database during a refresh.
  All connection strings built from `$DbServer_…$` / `$DbName_…$` track
  it automatically.
- A new web server is added to the env's *Servers* tab and your
  scripts targeting `$ServerNames_WebServer$` immediately deploy to it.

A good rule of thumb: if you're about to type a server name or
database name into a variable value, stop and check whether one of
these lookups already covers it.

## Where these are populated from

- The **deployment context** properties are populated by the Monitor /
  Runner when a request starts.
- The **server**, **database**, **Endur** and **reporting / SSIS**
  properties are populated from the corresponding tabs on the
  environment in DOrc.

So the way to *change* what one of these resolves to is to change the
underlying environment configuration (Servers tab, Databases tab,
etc.), not to override the lookup itself.

## Related

- [Managing Variable Values](Managing-Variable-Values) — how to set,
  edit and delete variable values that *use* these lookups.
- [Architecture](Architecture) — where these get resolved in the
  deployment flow.
