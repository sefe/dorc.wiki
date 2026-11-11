# DevOps Orchestrator (DOrc)

Welcome to the DOrc user wiki. DOrc is the deployment engine teams use
to ship applications, schemas and configuration into the environments
they own — without writing bespoke pipelines for every project.

This wiki is for **users** of DOrc: release managers, application
engineers, support, and anyone who needs to push a build, troubleshoot
a deployment, or look up who owns an environment. If you're working on
the DOrc codebase itself, see the
[GitHub repository](https://github.com/sefe/dorc) and its
[`README.md`](https://github.com/sefe/dorc/blob/main/README.md), or
start at [Working on DOrc](Working-on-DOrc).

## What DOrc gives you

- A single place to launch deployments to any environment you have
  access to, from non-prod to production, running either PowerShell
  or Terraform components.
- A catalogue of **projects** that link Azure DevOps build artefacts to
  the components that install them.
- A catalogue of **environments** — the servers, databases and
  variables that make up each deployable target.
- Per-environment **variables** (regular and secret) that scripts read
  at deploy time, so the same component can ship to many environments
  without changing code.
- Real-time deployment progress (over SignalR) and an audit history
  covering most requests, environment, project and variable changes —
  see [Audit & History](Audit-and-History) for the precise scope and
  its current gaps.

## Start here

| If you want to…                                          | Start here                                                                                          |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Understand what DOrc is and when to use it               | [Why use DOrc](Why-use-DOrc)                                                                        |
| See how the system fits together                         | [Architecture](Architecture)                                                                        |
| New to DOrc terminology                                  | [Glossary](Glossary)                                                                                 |
| Question I keep hearing                                  | [FAQ](FAQ)                                                                                           |

## Using DOrc

| If you want to…                                          | Start here                                                                                          |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Launch a deployment                                       | [Deploying a Build](Deploying-a-Build)                                                              |
| Refresh a non-prod environment from prod                 | [Bundles](Bundles)                                                                                   |
| Manage environments — create, clone, attach servers      | [Environments](Environments)                                                                         |
| Understand projects and their component trees            | [Projects and Components](Projects-and-Components)                                                  |
| Add or update environment variables                      | [Managing Variable Values](Managing-Variable-Values) · [Variables and Properties](Variables-and-Properties) |
| Look up the built-in environment properties              | [Built-in Environment Properties](Built-in-Environment-Properties)                                  |
| Manage long-running daemons                               | [Daemons](Daemons)                                                                                   |
| Track who changed what                                    | [Audit & History](Audit-and-History)                                                                |
| Diagnose a failing deployment                             | [Troubleshooting Deployments](Troubleshooting-Deployments)                                          |
| Use the standard PowerShell deployment scripts            | [Generic Project Scripts](Generic-Project-Scripts)                                                  |

## Access and integration

| If you want to…                                          | Start here                                                                                          |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Understand who can do what                                | [Roles & Access Control](Roles-%26-Access-Control) · [Access Levels Cheat-Sheet](Access-Levels-Cheat-Sheet) · [Feature RACI & Object Protection Matrix](Feature-RACI-and-Object-Protection-Matrix) |
| Hook a project up to its Azure DevOps builds              | [Linking Azure DevOps Builds](Linking-Azure-DevOps-Builds)                                          |
| Drive DOrc from the REST API                              | [REST API Reference](REST-API-Reference) · [Authentication and API Clients](Authentication-and-API-Clients) |
| Automate from PowerShell or the command line              | [PowerShell and CLI Tools](PowerShell-and-CLI-Tools) · [Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29) |
| See what else DOrc talks to                                | [Integrations](Integrations)                                                                         |

## Operating DOrc

| If you want to…                                          | Start here                                                                                          |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Stand up or configure a DOrc instance                     | [Installation and Configuration](Installation-and-Configuration)                                    |
| Understand deployment identities                          | [Deployment Identities](Deployment-Identities)                                                       |
| Build a new DOrc deployment node                          | [Deployment Node Setup](Deployment-Node-Setup)                                                       |
| Run multiple Monitor instances                             | [Monitor High Availability](Monitor-High-Availability)                                              |
| Apply a new release                                        | [Release and Upgrade Guide](Release-and-Upgrade-Guide)                                              |
| Find out the version running and what changed              | [Release Notes](Release-Notes)                                                                      |
| See where the project is heading                           | [Roadmap](Roadmap)                                                                                  |

## Contributing to DOrc

| If you want to…                                          | Start here                                                                                          |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Build, run, and test DOrc itself                           | [Development and Build](Development-and-Build)                                                      |
| Find the contributor entry point                            | [Working on DOrc](Working-on-DOrc)                                                                  |

## A few key ideas to start with

- **Browsing is open, acting is gated.** Anyone with a DOrc login can
  see every project and every environment. Running deployments,
  editing variables and revealing secret values require explicit
  access.
- **Environments are owned.** Every environment has at least one owner
  (and at most two). Owners decide who can deploy and who can read
  secrets.
- **Variables resolve at deploy time.** A variable like `$DbServer_AppDB$`
  is replaced with the right server for the environment you're
  deploying to. Scripts stay generic.
- **Most things are audited, but not everything.** Deployments,
  variable changes, project edits, script edits, and environment
  access-list changes are recorded. Some areas — notably bundle
  definition changes, and access-list changes on *projects*
  specifically — currently are not. See
  [Audit & History](Audit-and-History) for the precise, current scope.

## Superseded page names

A few older page titles are kept as short pages that link to their
replacement, so existing bookmarks and search results still resolve:
[Deploy Account](Deploy-Account) → [Deployment Identities](Deployment-Identities);
[Running a Bundle](Running-a-Bundle) and
[Bundled Requests](Bundled-Requests) → [Bundles](Bundles);
[API Privilege Reference](API-Privilege-Reference) →
[Roles & Access Control](Roles-%26-Access-Control).

---

> Working on DOrc itself rather than using it? See
> [Working on DOrc](Working-on-DOrc) and the
> [`README`](https://github.com/sefe/dorc/blob/main/README.md) in
> the repo.
