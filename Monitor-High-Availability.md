# Monitor High Availability

DOrc's **Monitor** is the service that picks up queued deployment
requests and dispatches them to a Runner. In a high-availability
(HA) setup, multiple Monitor instances run side-by-side and
coordinate via RabbitMQ so that:

- A deployment for any one environment is always handled by exactly
  one Monitor at a time. **No parallel deployments to the same env.**
- If the Monitor that's currently working an environment dies, the
  lock is released automatically and another Monitor picks up the
  next request without operator intervention.
- Different environments can run simultaneously across different
  Monitors, so adding Monitor instances scales the total throughput
  of the system.

This page is the practical view of HA: what to expect, how to tell
it's working, and what to do when something looks wrong. The deeper
installation / OAuth-config details for whoever stands up the
infrastructure live in the developer docs in the repo
(`docs/HIGH_AVAILABILITY.md`).

## What HA changes for you

| Before HA                                                | With HA                                                      |
| -------------------------------------------------------- | ------------------------------------------------------------ |
| One Monitor; if it falls over, every deployment stops.   | Multiple Monitors; one falling over doesn't stop deployments. |
| All environments serialise behind one process.           | Different environments can run on different Monitors.         |
| Restarting / patching the Monitor blocks deployments.    | You can take one Monitor down for patching with no downtime.  |

What does **not** change:

- A single environment is still strictly serialised. Two requests
  for the same environment never run in parallel, regardless of how
  many Monitors are up.
- The user experience on `/deploy` and `/monitor-requests` is
  identical — you don't see which Monitor handled a request.

## How DOrc decides who handles a request

DOrc uses RabbitMQ **quorum queues with a single active consumer** as
its lock primitive. For each environment, there's a queue
(`lock.env:<EnvName>`); only one Monitor at a time can consume from
it. Whichever Monitor wins the consume slot owns the lock for that
environment, processes any queued requests for it, and only then
acknowledges the message — releasing the lock for the next Monitor
in line.

If the winning Monitor dies, RabbitMQ redelivers the unacknowledged
message to the next available consumer automatically. No human in
the loop, no script to run.

## How to tell HA is enabled

You don't see HA directly in the website. The signals are:

- The DOrc instance is configured against a **RabbitMQ cluster**,
  not just a database.
- Two or more `DeploymentActionService*` Windows services exist —
  often on different hosts.
- The Monitor logs (per node) reference RabbitMQ
  exchanges/queues like `dorc.<env>` and `lock.env:<EnvName>`.

If you're a user and need to know whether your DOrc is HA-enabled,
ask whoever runs DOrc; from a deployment's point of view nothing
visible changes.

## What to expect during failover

When a Monitor instance crashes or is taken down:

1. RabbitMQ detects the dropped consumer.
2. The next Monitor in the consumer list takes over the affected
   environments.
3. Any queued requests for those environments resume processing
   within seconds.

There is **no** deployment-level retry: if a request was already
running on the Runner when the Monitor died, the in-flight
PowerShell completes (or fails) on its own — the Runner is
independent of the Monitor for that single request. The next
Monitor picks up *subsequent* requests.

## What to expect during planned maintenance

Patching a Monitor host is safe to do without notice:

- Stop the Monitor service on host A.
- Host B's Monitor immediately takes over A's environments.
- Patch / reboot A.
- Bring its Monitor back up. RabbitMQ rebalances consumers
  automatically.

Users should see no impact on `/deploy` or `/monitor-requests`.

## Multi-tenancy

Multiple DOrc instances (e.g. PROD, STAGING, DEV) can share the same
RabbitMQ cluster — each instance writes to its own exchange
(`dorc.prod`, `dorc.staging`, etc.) so they're isolated even when
the underlying broker is shared.

## Operator checks

If something looks off, the per-Monitor logs are the authoritative
view. Things to look at:

- **Both Monitors are showing "waiting for lock" on every
  environment.** Something is holding every queue. Check RabbitMQ
  cluster health.
- **One environment's deployments aren't progressing while others
  are.** That single environment's queue is stuck. Look at its
  RabbitMQ queue depth and consumer state.
- **Authentication failures in Monitor logs.** The OAuth client
  used by the Monitor to talk to RabbitMQ is misconfigured.
  Re-issue / re-roll the secret as documented in the developer HA
  setup guide.

## Common situations from a user's point of view

- **My request is stuck on Pending after a Monitor crash.** Wait a
  few seconds — failover is automatic. If it persists for minutes,
  every Monitor is down (escalate to whoever runs DOrc).
- **Two Monitors are visible in Windows services and only one
  shows activity.** Expected — the second is consuming a different
  set of environments. Look at its environment-specific logs to
  confirm.
- **I see two requests for the same env queued, only one is
  running.** Also expected. Same-environment requests serialise.

## Related

- [Architecture](Architecture)
- [Deploying a Build](Deploying-a-Build)
- [Troubleshooting Deployments](Troubleshooting-Deployments)
