# Daemons

A **daemon** in DOrc is a long-running process — typically a Windows
service — that lives on a server in an environment. Examples:

- A worker service that drains a queue.
- A scheduled job runner.
- A custom side-car that keeps something in sync with a third party.

DOrc tracks daemons so that:

- You can attach them to an environment / server and have a single
  place to see "what's running where".
- The Monitor can probe them and surface health on the *Daemons* tab
  of the environment.
- The catalogue page (`/daemons`) tells you the version /
  account / last-seen state across every environment in one view.

## Where daemons appear in DOrc

| Page                    | What it's for                                                            |
| ----------------------- | ------------------------------------------------------------------------ |
| `/daemons`              | The global catalogue of daemon definitions.                              |
| `/daemons/audit`        | The audit trail for daemon definition changes.                           |
| Environment → *Daemons* | Daemons attached to this specific environment, with last-seen status.    |
| Server attach dialog    | Attaching a daemon to a server lives here.                               |

## What's on a daemon definition

| Field           | What it's for                                                              |
| --------------- | -------------------------------------------------------------------------- |
| **Name**        | The Windows service name (or process name) the Monitor will probe.         |
| **Display Name**| Human-friendly label shown in the UI.                                      |
| **Account Name**| The account the daemon runs as. Used by the Monitor when probing remotely. |
| **Service Type**| A free-form classification (e.g. `Worker`, `Scheduler`, `Sync`).           |

Once defined, a daemon can be **attached** to one or more servers.
Attaching gives DOrc what it needs to look the daemon up: the daemon
definition + the specific host.

## Permissions

| Action                                       | Who can do it                                  |
| -------------------------------------------- | ---------------------------------------------- |
| Browse `/daemons` / view a daemon            | Any signed-in user.                            |
| Create a new daemon definition               | **PowerUser** or **Admin**.                    |
| Edit a daemon definition                     | **PowerUser** or **Admin**.                    |
| Delete a daemon definition                   | **Admin** only.                                |
| Attach a daemon to a server / detach         | **PowerUser** or **Admin**.                    |

The *Manage Daemon* / *Add Daemon* buttons are hidden from users
without the role.

## Creating a new daemon

1. Open `/daemons` and click *Add Daemon*. (Hidden if you don't have
   PowerUser or Admin.)
2. Enter:
   - **Name** — must match the actual service / process name on the
     target servers.
   - **Display Name** — what you want to see in the UI.
   - **Account Name** — the user the daemon runs under (e.g.
     `DOMAIN\\svc-mything`).
   - **Service Type** — your team's classification, e.g. `Worker`.
3. Save.

The daemon now appears on `/daemons`. To make it visible on an
environment, attach it to one of that environment's servers.

## Attaching a daemon to a server

1. Open the server in `/servers`, or open the environment and use
   the *Servers* tab to navigate to a server.
2. In the *Daemons* section, attach the daemon definition you just
   created.
3. The daemon will start appearing on every environment that includes
   that server, and the Monitor will begin probing it.

Detaching is the inverse — it removes the daemon from the server's
attached list, but doesn't delete the daemon definition.

## Health and probing

The Monitor periodically probes attached daemons. The result is
reflected in two columns on the daemon's row in the environment's
*Daemons* tab:

- **Last seen at** — the timestamp of the last successful probe.
- **Last seen status** — the most recent status the Monitor recorded
  (`Running`, `Stopped`, `Unknown`, etc.).

If you see a stale `Last seen at` or a status you don't expect, the
likely causes are:

- The daemon's *Account* lacks remote-query rights on the target
  server.
- The Monitor host can't reach the target server (firewall, DNS).
- The service name on the daemon definition doesn't match the actual
  service name on the box (typo).

## Auditing changes

Every create / update / delete on a daemon definition is recorded.
Open `/daemons/audit` for the global view, or look at the *History*
tab of the daemon itself for that single daemon's history.

## Common situations

- **"I can't see the create-daemon button."** You don't hold
  PowerUser or Admin. Ask whoever administers DOrc directory groups.
- **"The daemon shows as Unknown on every environment."** The
  Monitor can't probe it. Check connectivity and the configured
  *Account Name*.
- **"I deleted a daemon but environments still show it."** Refresh
  the environment page; if it persists, the daemon is still
  attached to one of its servers — detach it on the server first.
- **"Two daemons appear with the same name."** A daemon definition
  is global — re-using the same Windows service name across teams
  causes confusion. Pick distinctive `Name` values per service.

## Related

- [Environments](Environments)
- [Roles & Access Control](Roles-%26-Access-Control)
- [Audit & History](Audit-and-History)
