# Variables and Properties

**Audience:** anyone new to DOrc's configuration model, before diving
into the day-to-day pages below.

DOrc keeps deployment scripts generic by separating **what a piece of
configuration is called** from **what value it has on a given
environment**. This page explains that model once, conceptually; the
pages it links to cover the corresponding day-to-day tasks.

> **Variable vs property.** DOrc's UI and newer documentation say
> *variable*; the API, database, and some older material say
> *property*. They mean the same thing — expect to see both.

## Definition vs value

| Concept                 | What it is                                                                  | Where it's managed                                    |
| -------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------- |
| **Variable definition**   | The name of the variable, whether it's flagged **secure**, and whether it's an **array**. Shared globally across every environment. | `/variables`, by **PowerUsers**. |
| **Variable value**       | The value that definition has on one specific environment.                       | The environment's **Variables** tab, by anyone with **Write** on that environment. |

Creating or renaming a definition is a PowerUser action because it
affects every environment; setting a *value* only affects the one
environment you're editing.

## Built-in properties

Alongside variables you define yourself, DOrc resolves a fixed set of
**built-in properties** at deploy time — environment name, resolved
database server/name lookups (`$DbServer_<Type>$`), resolved server
lists (`$ServerNames_<Type>$`), and deployment-context values like the
build number and drop folder. These require no setup; see
[Built-in Environment Properties](Built-in-Environment-Properties) for
the full, repository-verified list.

## Why build variables from lookups, not literals

A variable value can be a literal (`8080`) or reference a lookup like
`$DbServer_AppDB$`, which DOrc resolves from the environment's
**Databases** and **Servers** tabs at deploy time. Prefer lookups for
anything environment-topology-shaped (server names, database names) so
that moving a database or adding a server updates every dependent
variable automatically, instead of requiring a find-and-replace across
every environment.

## Secret variables

A variable definition can be flagged **secure**. Its value is masked
in the UI, exports, and audit history unless the viewer holds
**Read Secrets** on that environment — independent of whether they can
edit the environment at all. See
[Roles & Access Control](Roles-%26-Access-Control).

## Per-request overrides

A variable's stored value on an environment can be overridden for a
single deployment request, without changing what's stored on the
environment — useful for a one-off correction. See
[Deploying a Build](Deploying-a-Build).

## Where to go next

| You want to…                                             | Go to                                                            |
| ------------------------------------------------------------ | --------------------------------------------------------------- |
| Add, edit, or delete a variable's value on an environment    | [Managing Variable Values](Managing-Variable-Values)             |
| Look up a specific built-in lookup                           | [Built-in Environment Properties](Built-in-Environment-Properties) |
| Bulk export/import variables via PowerShell                  | [Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29) |
| Understand who can read or change what                       | [Roles & Access Control](Roles-%26-Access-Control)               |
| See who changed a value and when                              | [Audit & History](Audit-and-History)                             |

## Related

- [Environments](Environments)
- [Deploying a Build](Deploying-a-Build)
- [Glossary](Glossary)
