# Troubleshooting Deployments

A single page collecting the failure modes that come up most often,
with the fastest path to a fix. Skim the headings to find the
symptom that matches yours.

If your situation isn't here, the per-component logs on
`/monitor-requests` are almost always the right next step — every
script in the deployment writes its output to that view.

---

## "Deploy" is greyed out / disabled

You don't have **Write** on the chosen environment. Read access
alone shows the page; running a deployment requires a per-environment
grant.

**Fix.** Ask one of the environment's Owners (or an Admin) to add
you, or your AD/Entra group, to the access list with **Write**. After
the grant, sign out and back in so DOrc picks up your refreshed
claims.

See [Roles & Access Control](Roles-%26-Access-Control).

---

## The build dropdown on `/deploy` is empty

DOrc looks up Azure DevOps pipelines whose name matches the
project's *Build Definition Regex*, in the *Azure DevOps Project(s)*
listed on the project. If nothing matches, the dropdown is empty.

**Check, in order:**

1. The build pipeline has at least one *successful* build with
   published artefacts.
2. The pipeline name actually matches the project's regex. Start with
   a permissive pattern (e.g. `^MyService`) and tighten once builds
   appear.
3. The pipeline lives in one of the *Azure DevOps Project(s)* the
   project lists. Multiple projects are separated with `;`.

See
[Linking Azure DevOps Builds](Linking-Azure-DevOps-Builds).

---

## The request is stuck on *Pending*

Deployments are picked up by the **Monitor**. If a request never
moves out of *Pending*, the Monitor isn't seeing it (or isn't
running).

**Check:**

- Are *other* requests for *other* environments processing? If yes,
  the issue is environment-specific — most likely an HA lock held
  by a second Monitor (see [Monitor High Availability](Monitor-High-Availability)).
- Is anything else running against this environment? DOrc serialises
  per environment.
- Is there an HA coordination-layer outage? Check with whoever runs
  DOrc infrastructure.
- Is the Monitor service running on at least one DOrc node? If
  every Monitor is down, every request is stuck.

If you suspect a stuck lock, the Monitor logs will say so explicitly
(it logs the environment lock acquisition / release each cycle).

---

## Deployment fails with "Access is denied" on a target server

The deploy account isn't authorised on the target.

**Check:**

1. The deploy account is a **Local Administrator** on the target
   server. The account used is whichever `DORC_NonProdDeployUsername`
   or `DORC_ProdDeployUsername` is configured on `/configuration` —
   the same one for every environment of that prod / non-prod kind.
2. The deploy account has the four required user-rights assignments
   on the target: *Act as part of the OS*, *Create a token object*,
   *Log on as a batch job*, *Replace a process-level token*.
3. The deploy account's password isn't expired / locked. Test by
   logging in with it on the target.

See [Deploy Account](Deploy-Account).

---

## Script works locally but fails in DOrc with a "double-hop" / WinRM error

Symptoms include `Access is denied`, `WinRM cannot complete the
operation`, or auth failures when one PowerShell step opens a
session into another server.

**Fix.** Configure CredSSP delegation in Group Policy on the DOrc
node:

- *Allow delegating fresh credentials* — `wsman/*`,
  `wsman/*.<your.domain>`.
- *Allow delegating fresh credentials with NTLM-only server
  authentication* — `wsman/*.<your.domain>`.

See [Deployment Node Setup](Deployment-Node-Setup).

---

## A variable is resolving to the wrong value

Possibilities, in roughly increasing weirdness:

1. **You're looking at the environment's *Variables* tab, but the
   request used a per-request override.** Open the deployment on
   `/monitor-requests` — the Property Overrides used for that run
   are recorded with the request.
2. **You edited the value but the deployment was already in flight.**
   Variables are snapshotted into the request at creation time. New
   requests will use the new value; the in-flight one keeps the old.
3. **The variable inherits from a parent environment and the parent
   has a different value.** Override on the child or on the parent —
   pick the right scope.
4. **The variable is a built-in lookup (`$DbServer_<Type>$`,
   `$ServerNames_<Type>$`, etc.) and the underlying server / database
   attachment is wrong.** Edit the *Servers* / *Databases* tab on
   the environment, not the variable.

See [Managing Variable Values](Managing-Variable-Values) and
[Built-in Environment Properties](Built-in-Environment-Properties).

---

## "Required property X is not set" from a generic script

The script started, hit `Test-RequiredProperties`, and exited because
something it needs is missing.

**Check:**

- The exact property name in the error. Match it against the
  catalogue in [Generic Project Scripts](Generic-Project-Scripts).
- The component's *Property Overrides* on the project — most
  per-component arguments are set there, not on the environment.
- The environment's *Variables* tab for env-wide properties.

---

## A secret value is masked even though I'm an environment Owner

`Owner` does not imply `Read Secrets`. They are independent
privileges.

**Fix.** Have someone who holds **Read Secrets** on the environment
grant it to you. They must hold it themselves to grant it (the
privilege-escalation guard).

---

## I can't grant `Read Secrets` to someone else

DOrc rejects the change if you don't hold the privilege yourself.
Ask another Owner who does to issue the grant.

---

## I can't remove the last Owner of an environment

By design — every environment must have at least one Owner. Add the
new Owner first, then remove the old one. The cap is two Owners
total.

---

## The `Add Environment` / `Add Daemon` / `New Variable` button is missing

You don't hold the **PowerUser** role. Without it the create
controls are hidden across `/projects`, `/environments`,
`/variables`, `/scripts` and `/daemons`. Read access still works.

Ask whoever administers DOrc directory groups in your organisation.
You'll need to sign out and back in once you've been added.

---

## The DOrc.Cmdlet PowerShell module gets `401 Unauthorized` on every call

Your bearer token is missing or expired.

**Fix.** Refresh the token (e.g. through Postman's OAuth2 helper
against your DOrc Entra app) and call `Set-DOrcBearerToken -Token
$jwt` again before re-running the cmdlet.

See
[Bulk Variable Management (PowerShell)](Bulk-Variable-Management-%28PowerShell%29).

---

## A deployment "succeeded" but the change isn't live

A deployment is a sequence of components. Each component reports its
own status. Open the deployment on `/monitor-requests` and look at
the per-component grid — a component might be `Skipped` (excluded by
configuration), `NonProdOnly` (not run on a production env), or
`Disabled`.

If the component you cared about is *Disabled* on the project's
component tree, deployments won't run it regardless of how often
you click Deploy.

---

## "The system administrator has set policies to prevent this installation"

Windows Installer is policy-restricted on the deployment node.

**Fix.** On the DOrc node, configure Local Group Policy:

- *Computer Configuration → Administrative Templates → Windows
  Components → Windows Installer*: set *Disable Windows Installer*
  to **Never**.
- *Computer Configuration → Windows Settings → Security Settings →
  Software Restriction Policies*: create a new policy applying
  *Enforcement* to **all users except local administrators**.

See [Deployment Node Setup](Deployment-Node-Setup).

---

## "Why am I getting 403 from `/RefData` when I PUT a project?"

You don't have **Write** on the project, or you're attempting an
endpoint that's Admin-only.

**Quick map:**

- `PUT /RefData` (full project + components): **Write** on the
  project, or Admin.
- `POST /RefData` (create project + components in one shot): Admin
  only. Use `POST /RefDataProjects` first if you only have
  PowerUser.
- `DELETE /RefDataProjects/{id}`: Admin, or PowerUser with **Write**
  on the project.

See [API Privilege Reference](API-Privilege-Reference) and
[REST API Reference](REST-API-Reference).

---

## Where to escalate

- **Auth / role / group membership.** Whoever administers the DOrc
  directory groups (`Admin`, `PowerUser`) in your organisation.
- **Per-environment access (Write, Read Secrets, Owner).** An
  existing Owner of the environment, or an Admin.
- **Per-project access.** A user who holds the project's Owner
  privilege, or an Admin.
- **Platform issues — Monitor down, HA coordination-layer outage,
  deploy account password rotation.** Whoever operates the DOrc
  instance.

To look up who did what (and when), see
[Audit & History](Audit-and-History).
