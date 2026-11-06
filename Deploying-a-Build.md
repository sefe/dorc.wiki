# Deploying a Build

A *deployment request* is the standard way to ship a build to an
environment in DOrc. This page walks through it from a user's
perspective: what you need before you start, where to click, and how to
track progress afterwards.

## Before you start

You need:

1. **Access.** Confirm you have **Write** on the target environment.
   Read access alone lets you browse the page; the *Deploy* button is
   disabled if you cannot run requests against this environment. See
   [Roles & Access Control](Roles-%26-Access-Control) if you're unsure.
2. **A project.** The application you want to deploy must already be
   set up as a DOrc project. The project knows where its build artefacts
   come from (Azure DevOps URL + build-definition regex) and which
   PowerShell components run on deploy. New projects are created by
   PowerUsers — see the *Projects* page.
3. **A build to deploy.** The Azure DevOps build pipeline that produces
   your artefacts must have run successfully and the build's name must
   match your project's *Build Definition Regex*.

## Step by step

Open `/deploy` on the DOrc website.

### 1. Pick a project

Use the *Project* combo box. Projects are listed alphabetically by name.
Selecting a project filters the rest of the form to environments mapped
to that project.

### 2. Pick an environment

Use the *Environment* combo box. The list is filtered to environments
linked to your selected project that you have read access to.

DOrc loads the environment-specific information once you select it:

- Components defined on the project (the deployable units).
- Variables resolved for this environment (with any per-request
  overrides shown in the *Property Overrides* panel).
- Recently deployed builds for context.

### 3. Pick a build

The *Build* control lists Azure DevOps builds whose names match the
project's regex, sorted newest first. Build names are shown as

```
<Azure DevOps Project>;<Build Name>
```

Pick the build you want to deploy. Pre-release / unfinished builds will
not appear if the artefact hasn't been published.

### 4. Choose components

The component tree shows the deployable units defined on the project
(databases, services, websites, daemons, configuration steps, and any
Terraform-based components). Tick the ones you want to run. You can:

- Tick a parent to include it and everything underneath.
- Untick individual leaves to skip steps you don't want to re-run.

If you only need to redeploy a single component (say, just the
website), select that one. There's no requirement to run the full set.
See [Projects and Components](Projects-and-Components) for how the
tree is structured.

### 5. (Optional) override variables for this run

Use *Property Overrides* if you need to change a variable's value for
this deployment only — for example, to point one component at a
different connection string for the run. Overrides apply to the request
you're about to create; they do not change the environment's stored
value.

If you need a permanent change, edit the variable on the environment
itself instead. See [Managing Variable Values](Managing-Variable-Values).

### 6. Click *Deploy*

Confirm in the dialog. DOrc creates the request and returns a **request
ID**. The page jumps to the live status view for the new request, and
the same request appears on `/monitor-requests` immediately.

## Deploying a Build Bundle (`bundle.json`)

Some multi-pipeline projects publish a single **build bundle** pipeline
(for example, `<AppName>.Bundle`) whose drop artifact contains a
`bundle.json` manifest mapping individual DOrc components to their own
component build definitions and build numbers:

```json
{
  "items": [
    {
      "Component": "010 - Database Deploy",
      "BuildDefinition": "MyApp.Database",
      "Build": "MyApp.Database_release_26.11.06.1"
    },
    {
      "Component": "020 - Web API",
      "BuildDefinition": "MyApp.WebApi",
      "Build": "MyApp.WebApi_release_26.11.06.4"
    },
    {
      "Component": "030 - Web Portal",
      "BuildDefinition": "MyApp.Web",
      "Build": "MyApp.Web_release_26.11.06.2"
    }
  ]
}
```

> **Build Bundles (`bundle.json`) vs. Project Bundles (Make-Like-Prod):**
> A `bundle.json` build artifact pins a release bill-of-materials across
> multiple component pipelines and is deployed from the standard
> `/deploy` page (including to **Production** environments, provided the
> referenced component builds are pinned/retained). By contrast, a
> [Project Bundle (Make-Like-Prod)](Bundles) is a multi-step environment
> refresh workflow (data backup restore + copy-builds) that can only
> target non-production environments.

### How DOrc processes a `bundle.json` build

1. **Detection:** When you select a build definition containing `Bundle`
   in its name (or a file-share drop containing `bundle.json`), DOrc
   inspects the build's `drop` artifact for `bundle.json` (supporting
   both Azure DevOps Server Container `.zip` artifacts, GitHub Actions
   `.zip` artifacts, and UNC file-share drops).
2. **Component filtering & ordering:** DOrc expands the components you
   ticked on `/deploy` and matches them against `items` in
   `bundle.json`, preserving your project's component execution order.
   You can select all components in the bundle or tick only a subset.
3. **Per-component build validation & expansion:** DOrc groups the
   matched items by their target `(BuildDefinition, Build)`, validates
   that each referenced component build exists (and is **pinned** if
   deploying to a Production or Secure environment), resolves each
   component build's own `$DropFolder$`, and queues a separate
   deployment request per component build.
4. **Fail-fast validation:** If any selected component's referenced
   build has been deleted/purged or is not pinned when required, DOrc
   rejects the submission immediately with an error naming the missing
   build before queuing any requests.

## Tracking the request

`/monitor-requests` is the home for live and historical deployments.
Each row shows the project, environment, build, requestor, status and
timing. Clicking a row opens the per-component results, including the
full PowerShell output and any errors.

A request moves through these statuses:

- **Pending** — waiting for a Monitor to dispatch it.
- **Running** — a Runner is executing components. Components can pass,
  fail or be skipped individually.
- **Complete** — all selected components ran. Look at the per-component
  results for whether they all succeeded.
- **Failed** — terminated. The error and the failing component are
  recorded. Once a request is running, it cannot be cancelled — the
  PowerShell runs through to success or failure.

The page updates live as the deployment progresses over SignalR. If
your browser's live connection drops, the view can go stale until it
reconnects — refresh the page to catch up; the deployment itself
keeps running either way.

## Common situations

- **"No build definitions found"** — the project's build regex doesn't
  match any pipeline name, or the linked Azure DevOps projects are
  wrong. See
  [Linking Azure DevOps Builds](Linking-Azure-DevOps-Builds).
- **"Deploy" button disabled** — you don't have **Write** on the chosen
  environment. Ask one of its owners.
- **Component step "Access denied" on the target server** — the
  deployment identity isn't authorised. See
  [Deployment Identities](Deployment-Identities).
- **Variable resolves to the wrong value** — check the *Variables* tab
  on the environment first; a per-request override only applies to one
  run.

## Related

- [Projects and Components](Projects-and-Components)
- [Managing Variable Values](Managing-Variable-Values)
- [Linking Azure DevOps Builds](Linking-Azure-DevOps-Builds)
- [Troubleshooting Deployments](Troubleshooting-Deployments)
- [Audit & History](Audit-and-History) — to look up who deployed what.
- [Roles & Access Control](Roles-%26-Access-Control)
