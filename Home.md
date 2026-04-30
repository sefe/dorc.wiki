# Deployment Orchestrator (DOrc)

Welcome to the DOrc user wiki. DOrc is the deployment engine teams use to
ship applications, schemas and configuration into the environments they
own — without writing bespoke pipelines for every project.

This wiki is for **users** of DOrc: release managers, application
engineers, support, and anyone who needs to push a build, troubleshoot a
deployment, or look up who owns an environment. If you're working on the
DOrc codebase itself, see the
[GitHub repository](https://github.com/sefe/dorc) and its `README.md`.

## What DOrc gives you

- A single place to launch deployments to any environment you have access
  to, from non-prod to production.
- A catalogue of **projects** that link Azure DevOps build artefacts to
  the PowerShell scripts that install them.
- A catalogue of **environments** — the servers, databases and variables
  that make up each deployable target.
- Per-environment **variables** (regular and secret) that scripts read at
  deploy time, so the same component can ship to many environments
  without changing code.
- Real-time deployment progress and a complete audit history for every
  request, environment, project and variable change.

## Where to go next

### Get going

| If you want to…                                          | Start here                                                                                          |
| -------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Understand what DOrc is and when to use it               | [Why use DOrc](Why-use-DOrc)                                                                        |
| See how the system fits together                         | [Architecture](Architecture)                                                                        |
| Launch your first deployment                             | [Deploying a Build](Deploying-a-Build)                                                              |
| Understand who can do what                               | [Roles & Access Control](Roles-%26-Access-Control)                                                  |
| Quick cheat-sheet of who-can-do-what                     | [Access Levels Cheat-Sheet](Access-Levels-Cheat-Sheet)                                              |
| New to DOrc terminology                                  | [Glossary](Glossary)                                                                                |
| Question I keep hearing                                  | [FAQ](FAQ)                                                                                          |

### Day-to-day

| If you want to…                                          | Start here                                                                                          |
| -------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Add or update environment variables                      | [Managing Variable Values](Managing-Variable-Values)                                                |
| Look up the built-in environment properties              | [Built-in Environment Properties](Built-in-Environment-Properties)                                  |
| Hook a project up to its Azure DevOps builds             | [Linking Azure DevOps Builds](Linking-Azure-DevOps-Builds)                                          |
| Refresh a non-prod environment from prod                 | [Running a Bundle](Running-a-Bundle)                                                                |
| Manage environments — create, clone, attach servers      | [Environments](Environments)                                                                        |
| Track who changed what                                   | [Audit & History](Audit-and-History)                                                                |
| Diagnose a failing deployment                            | [Troubleshooting Deployments](Troubleshooting-Deployments)                                          |
| Use the standard PowerShell deployment scripts           | [Generic Project Scripts](Generic-Project-Scripts)                                                  |
| Manage long-running daemons                              | [Daemons](Daemons)                                                                                  |

### Automation & operations

| If you want to…                                          | Start here                                                                                          |
| -------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| Drive DOrc from PowerShell or HTTP                       | [REST API Reference](REST-API-Reference) · [API Privilege Reference](API-Privilege-Reference) · [Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29) |
| Build a new DOrc deployment node                         | [Deployment Node Setup](Deployment-Node-Setup)                                                      |
| Understand the deploy account                            | [Deploy Account](Deploy-Account)                                                                    |
| Run multiple Monitor instances                           | [Monitor High Availability](Monitor-High-Availability)                                              |
| Find out the version running and what changed            | [Release Notes](Release-Notes)                                                                      |
| See where the project is heading                         | [Roadmap](Roadmap)                                                                                  |

## A few key ideas to start with

- **Browsing is open, acting is gated.** Anyone with a DOrc login can see
  every project and every environment. Running deployments, editing
  variables and revealing secret values require explicit access.
- **Environments are owned.** Every environment has at least one owner
  (and at most two). Owners decide who can deploy and who can read
  secrets.
- **Variables resolve at deploy time.** A variable like `$DbServer_AppDB$`
  is replaced with the right server for the environment you're deploying
  to. Scripts stay generic.
- **Everything is audited.** Every deployment, variable change, project
  edit, script edit and access-list change is recorded.

---

> Working on DOrc itself rather than using it? See
> [Working on DOrc](Working-on-DOrc) and the
> [`README`](https://github.com/sefe/dorc/blob/master/README.md) in
> the repo.
