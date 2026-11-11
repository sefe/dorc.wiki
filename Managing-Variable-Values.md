# Managing Variable Values

Variables are how DOrc keeps deployment scripts generic. The same
component can deploy to *DEV*, *UAT* and *PROD* without script changes,
because the values that vary — server names, ports, accounts,
connection strings — live on the environment.

This page covers the day-to-day operations: adding a value, updating
one, deleting one, and the right way to wire up database variables so
they don't drift.

> **Who can do this?** Creating new variable definitions and setting or
> updating variable *values* (including secret variables via
> write-without-read) on an environment requires **Write** or **Owner**
> on that environment (or **PowerUser** / **Admin**). Reading or
> revealing the value of a *secret* variable requires an explicit
> **Read Secrets** grant.
> See [Roles & Access Control](Roles-%26-Access-Control).

## The two halves of a variable

DOrc separates the **definition** of a variable (its name, whether it
is secure, whether it is an array) from the **value** that the
definition has on a given environment.

- The definition lives on the **Variables** page (`/variables`) and is
  shared across all environments. Anyone with **Write** or **Owner** on
  at least one environment (or **PowerUser** / **Admin**) can create a
  new variable definition; renaming or toggling `Secure` / `IsArray` on
  an existing definition requires **PowerUser** or **Admin**.
- The value lives on the **Variables** tab of an individual environment.
  Setting or updating it (even for a secure variable) requires **Write**
  or **Owner** on that environment; revealing a secure value requires
  explicit **Read Secrets**.

You almost always want to add a *value* to an existing definition. If
the variable name doesn't exist yet, you can create it on `/variables`
if you have **Write** or **Owner** on an environment (or **PowerUser** /
**Admin**), then come back to your environment.

## Adding a value

1. Open `/environments`, find your environment, and open the
   **Variables** tab.

   ![image](https://github.com/user-attachments/assets/da757987-69ae-4201-8d66-5dde93516f42)

2. Type the variable's name in *Existing Variable Name*, the value in
   *Value*, and click *Add Variable Value*. The grid updates
   immediately.

   ![image](https://github.com/user-attachments/assets/5dbacea4-8dc3-455c-805b-693bd6b42122)

The value is now resolved into any deployment that runs against this
environment. Existing in-flight deployments are unaffected; they keep
the snapshot of variables they were given when the request was created.

## Updating a value

1. Open the environment's **Variables** tab.

   ![image](https://github.com/user-attachments/assets/9f83f80d-81d0-408a-ae13-2b3a4e7a422c)

2. Filter to the variable using the *Variable Name* search box or the
   column filters.

   ![image](https://github.com/user-attachments/assets/b3787f74-2c04-4018-976c-fe364e4a8976)

3. Click the pencil to edit the value, then *Save*.

   ![image](https://github.com/user-attachments/assets/784cd1bc-4af0-453b-a2bd-9ea2fbec11c5)

Every change is recorded — the previous value, the new value, who made
the change and when — and visible on `/variables/audit` and on the
per-variable audit page. See [Audit & History](Audit-and-History).

## Deleting a value

Same starting point: filter to the variable on the environment's
**Variables** tab and click the cross to remove the value from this
environment. The variable *definition* is untouched; only its value on
this one environment is removed.

![image](https://github.com/user-attachments/assets/52e0e30a-cf8d-4e93-abc8-dd6204d91184)

## Database variables — never hard-code

Database information for an environment lives in DOrc on the
**Databases** tab of the environment (and globally on `/databases`).
Each entry has a *Type* (e.g. `AppDB`, `Reporting`), a *Server*, and a
*Database Name*. Scripts read those by **type**, not by raw name, so
your variable values must reference them via lookups — never literal
server / database names.

### Lookups DOrc resolves at deploy time

| Use this in your variable value | DOrc resolves it to                                          |
| ------------------------------- | ------------------------------------------------------------ |
| `$DbServer_<Type>$`             | The server hosting the database of that type on this env.    |
| `$DbName_<Type>$`               | The database name for that type on this env.                 |
| `$ServerNames_<ServerType>$`    | The semicolon-separated list of servers of a given type.     |
| `$EnvironmentName$`             | The current environment's name.                              |
| `$EnvironmentServers$`          | All servers on the current environment.                      |

The full list of these built-in lookups is on
[Built-in Environment Properties](Built-in-Environment-Properties).

### Walk-through

1. On the environment's **Databases** tab, find the database you care
   about and note its *Type* — for example `AppDB`.

   ![image](https://github.com/user-attachments/assets/55f9e6f0-4c9d-45dc-bb41-d73ac2f716d1)

2. Wherever you'd otherwise have written the literal server name, write
   `$DbServer_AppDB$`. For the database name, write `$DbName_AppDB$`.

   ![image](https://github.com/user-attachments/assets/3903462c-ffaf-464a-aa91-0eb2b6decb3f)

> **Spaces in the type name** are replaced with underscores in the
> lookup. A database type called `App DB Reporting` is referenced as
> `$DbServer_App_DB_Reporting$`.

The same applies to other connection-string-style values: build them
out of `$DbServer_…$` / `$DbName_…$` (and other built-ins), so any
bundle or restore that re-points the database is reflected
everywhere automatically.

## Bulk import / export

For setting up a new environment from an existing one, or copying a
group of variables across, the DOrc PowerShell module lets you export
and import variables as CSV. See
[Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29).

## Common situations

- **"Variable Name not found".** The definition doesn't exist yet.
  Create it on `/variables` (available to anyone with **Write** or
  **Owner** on an environment, or **PowerUser** / **Admin**).
- **The value won't save.** You probably don't have **Write** or
  **Owner** on the environment. Ask an environment owner.
- **A secret value is shown as `****`.** You have **Write** (or
  **Owner**) which lets you set or update the secret value, but not
  **Read Secrets** to view it. An environment **Owner** or **Admin**
  can grant **Read Secrets**.
- **My change didn't apply to a running deployment.** Variables are
  snapshotted when a request is created. New requests use the updated
  value; in-flight ones keep the old one.

## Related

- [Built-in Environment Properties](Built-in-Environment-Properties)
- [Audit & History](Audit-and-History)
- [Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29)
- [Roles & Access Control](Roles-%26-Access-Control)
