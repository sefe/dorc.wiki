# Bulk Variable Management (PowerShell)

DOrc ships a PowerShell module — **`DOrc.Cmdlet`** — for everything you
don't want to do click-by-click in the website. Its primary job is
**bulk variable management**: export every variable on an environment
to a CSV, edit the CSV, and import it back. It also bundles small
helpers for token-based auth and user impersonation.

This page walks through the common workflows. If you're after the
underlying HTTP endpoints (project metadata, component trees), see
[REST API Reference](REST-API-Reference).

## What the module does

| Cmdlet                          | Purpose                                                                              |
| ------------------------------- | ------------------------------------------------------------------------------------ |
| `Export-DOrcProperties`         | Dump every variable + value on an environment to a CSV.                              |
| `Import-DOrcProperties`         | Apply variables / values from a CSV: creates missing definitions, sets values, updates existing values. |
| `Set-DOrcBearerToken`           | Attach a JWT to subsequent calls.                                                    |
| `Get-DOrcBearerTokenStatus`     | Check whether a token is currently set.                                              |
| `Clear-DOrcBearerToken`         | Forget the current token.                                                            |
| `Set-DOrcImpersonateUser`       | Optional `X-Impersonate-User` header for environments that record the upstream user. |
| `Clear-DOrcImpersonateUser`     | Stop sending the impersonation header.                                               |
| `Get-DOrcImpersonateUser`       | Show the impersonation header in effect.                                             |

## Installing the module

The module is published to your organisation's internal PowerShell
gallery (PSGallery / Proget / etc.). Once it's available there:

```powershell
Install-Module DOrc.Cmdlet -Scope CurrentUser
Import-Module  DOrc.Cmdlet
```

If you've got a copy on disk (e.g. extracted from a build artefact),
import it from the path instead:

```powershell
Import-Module "C:\Path\To\DOrc.Cmdlet\DOrc.Cmdlet.psd1" -Force
```

## Authenticating

The module uses **JWT/Bearer tokens** for authentication. Get one by
signing into DOrc the same way the website does (e.g. via Postman's
OAuth2 helper against your Entra application), and hand it to
`Set-DOrcBearerToken`:

```powershell
$jwt = "<JWT_TOKEN>"
Set-DOrcBearerToken -Token $jwt
```

The token applies to every cmdlet call until you clear it with
`Clear-DOrcBearerToken`. `Get-DOrcBearerTokenStatus` tells you whether
a token is currently set.

For one-off calls you can pass `-BearerToken` per cmdlet instead:

```powershell
Export-DOrcProperties -ApiUrl $DorcApiUrl `
                      -Environment "DEV01" `
                      -CsvFile "C:\Temp\dev01-export.csv" `
                      -BearerToken $jwt
```

> The module does not fall back to Windows Integrated auth. You must
> supply a JWT.

## Exporting an environment's variables

```powershell
Export-DOrcProperties `
    -ApiUrl      "https://YourDorcPortal" `
    -Environment "DEV01" `
    -CsvFile     "C:\Temp\dev01-export.csv"
```

The CSV has four columns:

| Column         | Meaning                                                            |
| -------------- | ------------------------------------------------------------------ |
| `Environment`  | The variable's scope — usually the environment name.               |
| `PropertyName` | The variable name (the definition).                                |
| `Value`        | The value of the variable on this environment.                     |
| `IsSecured`    | `True` for secret variables.                                       |

You'll only see meaningful values in the `Value` column for variables
you have **Read Secrets** on. Secrets you don't have access to come
back masked.

## Importing variables from CSV

`Import-DOrcProperties` reads the CSV and applies it in three passes:

1. **Add missing definitions** — any `PropertyName` that doesn't exist
   yet is created (with the `IsSecured` flag from the CSV).
2. **Add missing values** — any `(Environment, PropertyName)` pair that
   doesn't have a value is created.
3. **Update existing values** — any pair that has a different value
   than the CSV is updated to match the CSV.

```powershell
Import-DOrcProperties `
    -ApiUrl  "https://YourDorcPortal" `
    -CsvFile "C:\Temp\dev01-export.csv"
```

The cmdlet validates each row before sending it: blank `PropertyName`
or blank `Value` aborts the import with a clear error.

> **Permissions still apply.** You need **PowerUser** to create new
> variable definitions, **Write** on the target environment to set
> values, and **Read Secrets** to read or set secret values. The
> import will fail per-row if you don't have what's needed.

## Cloning variables from one environment to another

The most common use of these cmdlets is "give me an environment that
looks like this other environment":

```powershell
$jwt = "<JWT_TOKEN>"
Set-DOrcBearerToken -Token $jwt

# 1. Pull from the source.
Export-DOrcProperties -ApiUrl $DorcApiUrl `
                      -Environment "PROD01" `
                      -CsvFile "C:\Temp\prod01.csv"

# 2. Edit the CSV — change the Environment column to the target,
#    and replace any environment-specific values
#    (server names, paths, credentials).

# 3. Push to the target.
Import-DOrcProperties -ApiUrl $DorcApiUrl `
                      -CsvFile "C:\Temp\prod01-cloned.csv"
```

For "clone an environment", DOrc also has a one-click *Clone
Environment* button on `/environments` that copies the environment
itself plus its variables — see
[Roles & Access Control](Roles-%26-Access-Control) for who can use it.
Use the cmdlet route when you need to selectively copy / transform
values rather than all-or-nothing.

## Optional impersonation header

If your DOrc instance is configured to log an upstream user (e.g. a CI
pipeline acting on someone's behalf), set the impersonation header:

```powershell
Set-DOrcImpersonateUser                          # current Windows user
Set-DOrcImpersonateUser -Username "ben@example"  # specific user
```

Clear when you're done:

```powershell
Clear-DOrcImpersonateUser
```

This header has no effect unless DOrc is configured to read it; it is
not a substitute for the bearer token.

## Common situations

- **`401 Unauthorized` on every call.** Token isn't set or has
  expired. Refresh it and call `Set-DOrcBearerToken` again.
- **`403 Forbidden` on import.** Your bearer token is for a user who
  lacks PowerUser (for new definitions) or Write on the environment
  (for values). Ask whoever owns the environment to grant access.
- **Some secret values come back as `****` on export.** Expected if
  you don't have **Read Secrets** on the source environment.
- **Import looks like it succeeded but nothing changed.** Check the
  CSV's `Environment` column matches an environment name DOrc knows
  about — typos here silently produce no effect.
