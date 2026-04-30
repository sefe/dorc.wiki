# Deploy Account

This page explains the deploy account that DOrc uses to run your
PowerShell scripts on target servers — what it's called, where it's
configured, and what privileges it needs.

It's written for users who need to know *why* a deployment is failing
on a target server. If you're standing up a new DOrc node from
scratch, also see [Deployment Node Setup](Deployment-Node-Setup).

## The deploy accounts

Every DOrc instance has two deploy accounts — one for non-production
environments and one for production:

| Purpose         | Username config value           | Password config value           |
| --------------- | ------------------------------- | ------------------------------- |
| Non-production  | `DORC_NonProdDeployUsername`    | `DORC_NonProdDeployPassword`    |
| Production      | `DORC_ProdDeployUsername`       | `DORC_ProdDeployPassword`       |

These are **DOrc instance config values**, set on `/configuration`
(and during DOrc installation). Whether a deployment uses the prod
or non-prod pair is decided by the *IsProduction* flag on the Monitor
service that picks the request up — the platform decides, not the
project.

The same two accounts apply to every environment of the matching
prod / non-prod kind. There is no per-environment override of the
deploy account; changing it requires updating the DOrc-wide config
value (and thus affects every environment of that kind). Most users
do not need to touch these — they're owned by whoever operates DOrc.

## What the deploy account needs to be able to do

Whichever account you use, it has to have the right privileges on
**every server it deploys to** *and* on the DOrc node running the
Runner. Required privileges in the *Local Security Policy*
(`secpol.msc` → Local Policies → User Rights Assignment):

- Act as part of the operating system
- Create a token object
- Log on as a batch job
- Replace a process-level token

It also typically needs:

- Local Administrator on the target servers (to install services,
  start/stop services, write to `Program Files`, etc.).
- Database privileges sufficient for any DACPAC / SQL deployments
  it'll run.
- Network access between the DOrc node and every target server.

Setting these up on a new node is covered in
[Deployment Node Setup](Deployment-Node-Setup).

## CredSSP for nested PowerShell hops

DOrc uses CredSSP to allow scripts running on the Runner to make
authenticated remote calls onto target servers (the classic
"double-hop" problem). The DOrc node needs the following Group Policy
under **Computer Configuration → Administrative Templates → System →
Credentials Delegation**:

- *Allow delegating fresh credentials* — add `wsman/*` and
  `wsman/*.<your.domain>`.
- *Allow delegating fresh credentials with NTLM-only server
  authentication* — add `wsman/*.<your.domain>`.

If a deployment fails with "access denied" calling one server from
another, this is usually the first thing to check.

## How to tell which account a deployment ran as

On `/monitor-requests`, open the deployment's per-component results.
The PowerShell host header includes the running identity. If the
identity isn't the one you expected, the most likely causes are:

- The Monitor that picked the request up has the wrong production
  flag (configuration issue — talk to whoever runs DOrc).
- The `DORC_*DeployUsername` / `DORC_*DeployPassword` config values
  point at the wrong account, or were rotated and not updated. Check
  `/configuration`.
- The account exists but is locked, expired, or not in the right
  local groups on the target server.

## Common situations

- **"Access is denied" on the target server.** The deploy account
  isn't a local administrator on that target, or its privileges in
  Local Security Policy are missing. See the list above.
- **"The user name or password is incorrect".** The
  `DORC_*DeployPassword` config value is stale (e.g. after an AD
  password rotation). Update it on `/configuration`.
- **CredSSP-related errors when one script calls into another
  server.** Configure the Group Policy delegation entries above.
