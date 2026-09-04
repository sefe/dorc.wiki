# Projects and Components

**Audience:** anyone setting up a new application in DOrc, or trying
to understand how a project's deployable units are organised.

A **project** and its **component tree** are the DOrc-side definition
of "what does deploying this application actually do" — this page is
the conceptual companion to
[Linking Azure DevOps Builds](Linking-Azure-DevOps-Builds) (where the
artefacts come from) and
[Deploying a Build](Deploying-a-Build) (running a deployment).

## Project

A **project** is the top-level definition of an application in DOrc.
It holds:

- **Where its build artefacts come from** — an Azure DevOps
  organisation URL, one or more Azure DevOps project names to scan,
  and a build-name regex that decides which pipelines' builds appear
  in the deploy picker. See
  [Linking Azure DevOps Builds](Linking-Azure-DevOps-Builds).
- **Its component tree** — the deployable units, described below.
- **Its bundles**, if any — see [Bundles](Bundles).
- Optionally, a **source database** used to enumerate available data
  backups when running a bundle.
- Optionally, a **Terraform Git repository URL**, used by components
  configured to run Terraform instead of PowerShell.

Projects are created by **PowerUsers** or **Admins**; the creator is
automatically added to the project's access list with **Write** and
**Read Secrets** so they can populate it. See
[Roles & Access Control](Roles-%26-Access-Control).

## Component

A **component** is a node in a project's tree. Each component points
at either a PowerShell script or a Terraform configuration, and runs
when a deployment includes it. Components nest — deploying a parent
also deploys its children, in the order shown in the UI.

Key fields on a component (see [REST API Reference](REST-API-Reference)
for the full model):

| Field            | What it controls                                                              |
| ------------------ | ---------------------------------------------------------------------------------- |
| **Script/Terraform path** | Which script or Terraform source this component runs.                    |
| **Parent**         | Where it sits in the tree.                                                    |
| **Non-prod only**  | Hides the component when deploying to a production environment.              |
| **Stop on failure**| Halts the deployment if this component fails.                                |
| **Enabled**        | A disabled component stays in the tree but is always skipped.                |
| **PowerShell version** | Which PowerShell major version the Runner should use for this component. |
| **Component type** | PowerShell or Terraform.                                                     |

For Terraform components, additional fields select the Terraform
source (a shared folder, a Git repository, or a build artefact) and
any sub-path/branch needed to locate that component's Terraform
configuration — see [Architecture](Architecture) for how the Terraform
Runner uses them.

## How a deployment uses the tree

When you deploy, you choose which components to run for that request
(see [Deploying a Build](Deploying-a-Build)) — you don't have to run
the whole tree every time. DOrc walks the selected components
depth-first in tree order, running each one's script (or Terraform
plan) with the environment's resolved variables plus any per-request
overrides.

## Editing the tree

Editing a project's metadata or component tree requires **Write** on
the project (or the **Admin** role). The tree is typically edited
through the Web UI on `/projects`, or in bulk through the REST API —
see [REST API Reference](REST-API-Reference) for the editing model
(adding, moving, and removing components).

Most projects build their components from the open-source
[Generic Project Scripts](Generic-Project-Scripts) library rather than
bespoke PowerShell, so adding a new deployable unit is often
configuration (pick a script, set its properties) rather than writing
new code.

## Related

- [Linking Azure DevOps Builds](Linking-Azure-DevOps-Builds)
- [Deploying a Build](Deploying-a-Build)
- [Generic Project Scripts](Generic-Project-Scripts)
- [Bundles](Bundles)
- [REST API Reference](REST-API-Reference)
- [Roles & Access Control](Roles-%26-Access-Control)
