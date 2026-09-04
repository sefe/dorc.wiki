# Monitor High Availability

DOrc's **Monitor** is the service that picks up queued deployment
requests and dispatches them to a Runner or Terraform Runner. In a
high-availability (HA) setup, multiple Monitor instances run
side-by-side and coordinate through **Kafka-backed distributed
locking** so that:

- A deployment for any one environment is always handled by exactly
  one Monitor at a time. **No parallel deployments to the same env.**
- Different environments can run simultaneously across different
  Monitors, so adding Monitor instances scales the total throughput
  of the system.

This page is the practical view of HA: what to expect, how to tell
it's working, and what changed with the move to Kafka. Deeper
installation and configuration detail for whoever operates DOrc lives
in [Installation and Configuration](Installation-and-Configuration)
and the repository's `docs/` folder.

> **Source of truth.** Coordination is implemented in the
> `Dorc.Kafka.Lock` project and wired into the Monitor in
> `Dorc.Monitor/Program.cs` and
> `Dorc.Kafka.Client/Configuration/KafkaStartupGate.cs`. This page
> describes the current, repository-verified behavior; it supersedes
> any earlier RabbitMQ-based description.

## Two coordination modes

| Mode                         | When it applies                                              | Behavior                                                                |
| ----------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------------------- |
| **Kafka-backed distributed locking** | `Kafka:Enabled` is `true` **and** the Monitor's required Kafka settings (bootstrap servers, schema registry URL, and SASL credentials if configured) are all present at startup. | Environment locks are coordinated through a Kafka locks topic. Multiple Monitor replicas can run safely; each environment is still processed by exactly one Monitor at a time. |
| **Database-poll fallback**   | `Kafka:Enabled` is `false`, **or** it's `true` but one of the required settings above is missing or invalid at startup. | The Monitor polls the database directly for work, using an in-process, no-op lock. **This mode supports exactly one Monitor replica** — running a second replica in this mode causes concurrent deployments to the same environment, because there is no cross-process lock. |

**This choice is made once, at process startup, from configuration —
not from testing whether the Kafka broker is actually reachable.** A
Monitor that starts with `Kafka:Enabled=true` and complete settings
runs in Kafka-backed mode even if the broker later becomes
unreachable at runtime; it does not silently drop back to database
polling. Conversely, an incomplete Kafka configuration at startup
puts the Monitor into fallback mode for its entire run, regardless of
whether Kafka is actually reachable.

If you run a single Monitor instance, the database-poll fallback mode
is a normal, supported configuration. HA (multiple Monitor replicas)
requires Kafka-backed locking to be enabled and correctly configured
on every replica.

## What HA changes for you

| Without HA (or fallback mode)                             | With Kafka-backed HA                                          |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| One Monitor; if it falls over, every deployment stops.        | Multiple Monitors; one falling over doesn't stop deployments. |
| All environments serialise behind one process.                | Different environments can run on different Monitors.         |
| Restarting / patching the Monitor blocks deployments.          | You can take one Monitor down for patching with less disruption. |

What does **not** change:

- A single environment is still strictly serialised. Two requests
  for the same environment never run in parallel, regardless of how
  many Monitor replicas are up or which mode is active.
- The user experience on `/deploy` and `/monitor-requests` is
  identical — you don't see which Monitor handled a request.

## Lock loss can cancel an in-flight deployment

This is the most important behavior to understand before relying on
HA: **a Monitor losing its lock on an environment actively cancels any
deployment it has in flight for that environment, and terminates the
Runner process running it.** Losing the lock is not a passive,
side-effect-free handover — the in-flight request's cancellation token
is tied to the lock, so lock loss stops the work immediately rather
than letting it run to completion.

Practical implications:

- **There is no automatic deployment-level retry.** A deployment
  cancelled this way does not automatically resume or get resubmitted
  — a new deployment request has to be created.
- **Lock loss can happen without a Monitor actually crashing** — for
  example during a broker disruption that lasts longer than the
  configured session/lock-reacquisition window. Very short broker
  blips are tolerated without cancelling in-flight work, but this page
  does not publish exact timing thresholds, since they are tuned per
  instance — check your instance's Kafka lock configuration if you
  need the current values.
- Because of this, taking a Monitor down for planned maintenance is
  safer when you first let its in-flight deployments finish (or
  accept that they'll be cancelled) rather than assuming HA makes
  mid-deployment interruption free of consequences.

## How the lock works, conceptually

Each environment maps to a lock key. A Monitor replica acquires the
lock for an environment before processing requests against it, and
releases it when done. If the replica disappears (crash, network
partition, or a broker disruption long enough to exceed the
configured session window), the lock becomes available for another
replica to acquire — and, as above, that same condition is what
cancels the in-flight work tied to the lock.

Kafka is also used, independently of locking, as an optional
event-notification substrate: the API can publish request-lifecycle
and result-status events that the Monitor and other consumers react
to, as an alternative/complement to direct polling.

## How to tell HA is enabled

You don't see HA directly in the website. The signals are:

- The DOrc instance's Monitor configuration has `Kafka:Enabled=true`
  with complete settings, on every replica.
- More than one Monitor service instance is running (often on
  different hosts).
- The Monitor's own logs and diagnostics reflect Kafka connectivity
  rather than a fallback-mode warning logged at startup.

If you're a user and need to know whether your DOrc instance is
HA-enabled, ask whoever operates it — from a deployment's point of
view nothing visible changes either way, aside from the lock-loss
cancellation behavior above.

## What to expect during failover

When a Monitor instance crashes or loses its lock in Kafka-backed HA
mode:

1. Its lock ownership lapses (immediately on crash; after the
   configured session window on a network/broker disruption).
2. Any deployment it had in flight for that environment is cancelled
   and its Runner process is terminated, as described above.
3. Another Monitor replica acquires the lock and can process
   subsequently queued requests for that environment.

DOrc does not automatically resubmit the cancelled deployment. Only
requests that were still queued (not yet running) are unaffected and
proceed normally once a replica picks them up.

## What to expect during planned maintenance

In Kafka-backed HA mode, stopping one Monitor host lets another host's
Monitor take over its environments — but **any deployment that host
had in flight is cancelled**, not left to finish, per the behavior
above. Plan maintenance accordingly (drain or wait out in-flight
requests first if you want to avoid cancelling them).

In single-replica (fallback) mode, stopping the only Monitor pauses
all deployment processing until it (or a replacement) comes back up;
new requests queue as *Pending* until a Monitor is available again. An
in-flight deployment continues on its Runner independently of a plain
Monitor-process stop (there is no distributed lock to lose in this
mode), but see [Deployment Node Setup](Deployment-Node-Setup) for
other reasons a deployment might not survive an interruption.

## Multi-tenancy

Multiple DOrc instances (for example separate production and
non-production deployments of DOrc itself) can use independently
configured Kafka topics so their coordination and events stay
isolated, even if the underlying Kafka cluster is shared.

## Common situations from a user's point of view

- **My request is stuck on Pending.** Every Monitor able to process
  its environment may be down, or (in fallback mode) the single
  Monitor replica is down. Escalate to whoever operates DOrc.
- **My deployment failed abruptly with no clear PowerShell/Terraform
  error, around the same time as other disruption.** It may have been
  cancelled by a lock-loss event on its Monitor rather than failing on
  its own — check with whoever operates DOrc about Monitor/Kafka
  activity at that time, and resubmit the request.
- **I see two requests for the same environment queued, only one is
  running.** Expected — same-environment requests always serialise,
  in every mode.

## Related

- [Architecture](Architecture)
- [Installation and Configuration](Installation-and-Configuration)
- [Deploying a Build](Deploying-a-Build)
- [Troubleshooting Deployments](Troubleshooting-Deployments)
