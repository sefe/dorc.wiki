# Bulk Variable Management (PowerShell)

DOrc ships a PowerShell module — **`DOrc.Cmdlet`** — for bulk variable
management: export every variable on an environment to a CSV, edit the
CSV, and import it back. This page walks through that workflow using
the module's current, public cmdlets.

> **Source of truth.** This page reflects the current
> `src/Tools.DOrc.Cmdlet/DOrc.Cmdlet.psm1` on `main`. If you're
> scripting the underlying HTTP calls directly instead of using the
> module, see [REST API Reference](REST-API-Reference).

## What the module does

| Cmdlet                          | Purpose                                                                              |
| ---------------------------------| -------------------------------------------------------------------------------------- |
| `Export-DOrcProperties`         | Export every variable + value on an environment to a CSV.                            |
| `Import-DOrcProperties`         | Apply variables/values from a CSV: creates missing definitions, sets missing values, updates existing values. |
| `Connect-DOrcIdentityServer`    | Interactively sign in via your OAuth identity provider's browser login (Authorization Code + PKCE) and store the resulting token for subsequent calls. |
| `Set-DOrcIdentityServerConfig` / `Get-DOrcIdentityServerConfig` | Configure (or inspect) the identity-provider authority, client ID, and scope the module signs in against, when you need to sign in without relying on automatic discovery. |

## Installing the module

The module is built and attached to the packaged release archive
produced by the repository's release workflow. **Whether a given
[GitHub Release](https://github.com/sefe/dorc/releases) has that
archive attached varies** — publishing the archive to a release is a
separate, manual step from tagging the release, and recent public
releases have not consistently had it attached. Check the specific
release you want; if it has no attached archive, ask whoever builds
or operates your DOrc instance for a copy, or build the module
yourself from `src/Tools.DOrc.Cmdlet` — see
[Development and Build](Development-and-Build).

Once you have the `DOrc.Cmdlet` folder (from a release archive or a
local build), import it from disk:

```powershell
Import-Module "C:\Path\To\DOrc.Cmdlet\DOrc.Cmdlet.psd1" -Force
```

## Authenticating

`Export-DOrcProperties` and `Import-DOrcProperties` sign you in
automatically the first time you call them in a session: if no token
is already set, they call `Connect-DOrcIdentityServer -ApiUrl
<the same ApiUrl you passed>`, which resolves the identity provider's
authority, client ID, and scope automatically from `<ApiUrl>/ApiConfig`
and opens your system's default browser for an Authorization Code +
PKCE sign-in.

**This automatic path always uses `/ApiConfig` discovery — it does not
use anything you've set with `Set-DOrcIdentityServerConfig`.**
Manually configured settings are only used when you call
`Connect-DOrcIdentityServer` **without** `-ApiUrl` yourself, *before*
calling `Export-DOrcProperties`/`Import-DOrcProperties` — because
those cmdlets only attempt to sign you in when no token is already
set, a token you've already obtained manually is reused as-is.

If `/ApiConfig` discovery doesn't work for your instance, the working
recovery sequence is:

```powershell
# 1. Configure the identity provider yourself. The scope MUST include
#    your DOrc instance's own API scope (ask your operator for the
#    exact value; it is not a fixed, public constant) alongside the
#    standard OpenID Connect scopes — a scope of just
#    "openid profile offline_access" will sign you in but every
#    subsequent DOrc API call will be rejected, because DOrc's
#    OAuth-mode authorization policy requires that API scope on every
#    request.
Set-DOrcIdentityServerConfig -AuthorityUrl "https://identity.example.com" `
                              -ClientId    "dorc-cli" `
                              -Scope       "openid profile offline_access <your-dorc-api-scope>"

# 2. Sign in explicitly, WITHOUT -ApiUrl, so your manual configuration
#    is used instead of /ApiConfig discovery.
Connect-DOrcIdentityServer

# 3. Now call Export/Import — since a token is already set, they will
#    reuse it rather than triggering /ApiConfig discovery.
Export-DOrcProperties -ApiUrl "https://dorc.example.com" `
                       -Environment "TestEnvironment" `
                       -CsvFile "C:\Temp\testenvironment-export.csv"
```

## Exporting an environment's variables

```powershell
Export-DOrcProperties -ApiUrl "https://dorc.example.com" `
                       -Environment "TestEnvironment" `
                       -CsvFile "C:\Temp\testenvironment-export.csv"
```

The CSV has four columns:

| Column         | Meaning                                                            |
| -------------- | ------------------------------------------------------------------ |
| `Environment`  | The variable's scope — usually the environment name.               |
| `PropertyName` | The variable name (the definition).                                |
| `Value`        | The value of the variable on this environment.                     |
| `IsSecured`    | `True` for secret variables.                                       |

**Secret values and this export, precisely:**

- If you don't have **Read Secrets** on the environment, every secure
  variable's `Value` comes back as an **empty string** — not a masked
  placeholder like `****`.
- If *every* value the export would return is secure and you lack
  Read Secrets, the whole call is **rejected** (the API returns
  `403 Forbidden`) instead of returning an all-blank CSV.
- **Do not re-import an export you obtained without Read Secrets as if
  it were a full clone.** Doing so will write empty strings over any
  secure values that already exist on the target for those variable
  names. Get Read Secrets on the source environment first if the
  values you're cloning include secrets you need to carry over.

See [Roles & Access Control](Roles-%26-Access-Control).

## Importing variables from CSV

`Import-DOrcProperties` reads the CSV and applies it in three passes:
add any missing variable definitions, add any missing values, then
update any values that differ from the CSV.

```powershell
Import-DOrcProperties -ApiUrl "https://dorc.example.com" `
                       -CsvFile "C:\Temp\testenvironment-export.csv"
```

The cmdlet validates each row before sending it — a blank
`PropertyName` or blank `Value` aborts the import with a clear error.

> **Permissions, precisely.** Creating a new variable *definition*
> needs **PowerUser** (or Admin). Setting a *value* on an environment
> — secure or not — needs **Write** or **Owner** on that environment
> (or Admin); **Read Secrets is not required to set a secure value**,
> only to read back its decrypted value afterwards. The import fails
> per-row if you don't have what's needed.

## Cloning variables from one environment to another

The most common use of these cmdlets is "give me an environment that
looks like this other environment":

```powershell
# 1. Pull from the source (signs in interactively if needed).
#    Make sure you have Read Secrets on the source first if any of
#    its variables are secure and you need to carry those values over.
Export-DOrcProperties -ApiUrl "https://dorc.example.com" `
                       -Environment "ExampleSourceEnv" `
                       -CsvFile "C:\Temp\source-export.csv"

# 2. Edit the CSV — change the Environment column to the target,
#    and replace any environment-specific values
#    (server names, paths).

# 3. Push to the target. You need Write or Owner on the target
#    environment.
Import-DOrcProperties -ApiUrl "https://dorc.example.com" `
                       -CsvFile "C:\Temp\source-export-cloned.csv"
```

DOrc also has a one-click *Clone Environment* button on
`/environments` that copies the environment itself plus its variables
— see [Environments](Environments) for who can use it. Use the cmdlet
route when you need to selectively copy or transform values rather
than clone everything at once.

## Common situations

- **A browser window doesn't open / sign-in fails.** Confirm the
  authority/client ID/scope being used are right for your instance —
  ask whoever operates DOrc. If `/ApiConfig` discovery is the problem,
  use the manual sequence above.
- **Every call fails even though sign-in succeeded.** Your token's
  scope is missing your DOrc instance's API scope — see the manual
  configuration sequence above.
- **`403 Forbidden` on import.** Your signed-in identity lacks
  PowerUser (for new definitions) or Write/Owner on the environment
  (for values). Ask whoever owns the environment to grant access.
- **Secret values come back as blank strings on export, or the export
  fails outright.** Expected if you don't have **Read Secrets** on the
  source environment — see the export notes above. Do not re-import
  such an export expecting secrets to carry over.
- **Import looks like it succeeded but nothing changed.** Check the
  CSV's `Environment` column matches an environment name DOrc knows
  about — typos here silently produce no effect.

## Related

- [Variables and Properties](Variables-and-Properties)
- [Managing Variable Values](Managing-Variable-Values)
- [PowerShell and CLI Tools](PowerShell-and-CLI-Tools)
- [Authentication and API Clients](Authentication-and-API-Clients)
- [Roles & Access Control](Roles-%26-Access-Control)
