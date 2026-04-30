# Roadmap: Developer Portal with Continuous Deployment

This page is the forward-looking strategy for DOrc — where it's
heading beyond what's described elsewhere on the wiki. If you're
trying to use DOrc *today*, the relevant pages are
[Architecture](Architecture),
[Deploying a Build](Deploying-a-Build) and
[Roles & Access Control](Roles-%26-Access-Control).

The strategy turns DOrc from a deployment engine into a self-service
**developer portal**, with infrastructure-as-code, container, and
AI-assisted automation layered on top.

---

## Phase 1 — Developer portal foundation & Terraform Runner

**Goal.** Make DOrc the central developer portal, with a Terraform
Runner as the next major capability.

**What we're shipping:**

- **Service catalog.** A unified inventory of APIs, services, and
  infrastructure components, tagged with ownership, lifecycle stage
  and compliance status.
- **Terraform Runner.** Direct execution of Terraform from DOrc, with
  preconfigured workspace templates for AWS / Azure / GCP,
  policy-as-code guardrails, VCS-driven workflows (git integration),
  and real-time run logs / state synchronisation.
- **CI/CD integration.** Maintain parity with existing pipelines
  (GitHub Actions, Azure DevOps) so this layers on top of, not in
  place of, your current setup.

---

## Phase 2 — Cloud-native transition & containerisation

**Goal.** Move DOrc workloads onto cloud and container-based runtimes.

**What we're shipping:**

- **Kubernetes migration.** Containerised DOrc components (Docker),
  standardised deployment with Helm charts, multi-cloud-ready (EKS /
  AKS / GKE).
- **Observability & governance.** Centralised monitoring with
  Prometheus and Grafana, cost optimisation via resource tagging and
  auto-scaling.

---

## Phase 3 — Community adoption & ecosystem growth

**Goal.** Expand adoption and grow an ecosystem around the portal.

**What we're shipping:**

- **Self-service developer experience.** Low-code IaC templates for
  environment provisioning. Production-readiness scorecards.
- **Partner integrations.** A marketplace for verified Terraform
  modules. A plugin ecosystem for monitoring / security / cost tools.

---

## Phase 4 — Continuous optimisation

**Goal.** Use AI and feedback to keep improving.

**What we're shipping:**

- **AI-driven insights.** Cost anomaly detection. Drift remediation
  with auto-generated pull requests.
- **Feedback-driven roadmap.** Quarterly developer surveys, plus
  community governance through a Technical Steering Committee (TSC).

---

## Status

This page sketches direction, not dates. For the canonical list of
what is in flight and what is queued, see
[GitHub issues](https://github.com/sefe/dorc/issues) and
[milestones](https://github.com/sefe/dorc/milestones) on the
`sefe/dorc` repo. For what just shipped, see
[Release Notes](Release-Notes).

---

## What this means for users today

- The current deployment workflow on `/deploy` and `/monitor-requests`
  is not changing. New capabilities (Terraform Runner, containerised
  components) are additive — existing PowerShell-based projects
  keep working as they do.
- Terraform components are configurable today on `/projects` (see
  the *ComponentType* field on a component). If you're starting a
  new infrastructure piece and you have a choice, Terraform is the
  strategic direction.
- HA Monitors are available now — see
  [Monitor High Availability](Monitor-High-Availability).

What just shipped: [Release Notes](Release-Notes).
Where the day-to-day user view lives: [Home](Home).
