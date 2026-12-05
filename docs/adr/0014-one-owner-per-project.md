# ADR 0014 — One owner per project, set on its namespace

- **Status:** Proposed
- **Date:** 2026-11-30

## Context

Sign-in (ADR 0013) tells us who a user is. The next step, permissions, needs to
know who owns each VPC and EKS. Today every claim is owned by `guests` or by the
ingestor's default group, so nobody can tell whose infra is whose.

A **project** is a tenant, such as `atlas`. Each project has its own platform: a
VPC and an EKS cluster. Different teams can own the workloads on that cluster. A
dev team requests a platform for development and owns it. Production platforms
belong to the platform team.

Example:

| Project | Environment | Owner |
|---|---|---|
| `atlas` | prd | `platform` |
| `team-a` | dev | `team-a` |
| `team-b` | dev | `team-b` |

## Decision

**A project has one owner team. The owner is written once, on the project's
namespace on the management cluster.**

- The annotation is `terasky.backstage.io/owner: group:default/<team>`, in
  platform-gitops `infra-requests/<project>/<environment>/namespace.yaml`.
- The Backstage ingestor copies it to every claim in the namespace
  (`inheritOwnerFromNamespace`). A claim does not name its owner.
- A dev team's platform is its own project. A prd project is owned by
  `platform`.
- The create forms ask for project and environment in one field, so a dev team's
  project cannot be combined with prd. They have no owner field.
- Kyverno (`require-project-owner`) refuses a claim in a namespace with no owner,
  and a claim that sets its own owner, because that one would win.

## Alternatives rejected

- **The owner on each claim, from the team that requests it.** The form would
  ask for a team. Rejected: a dev team has its own project, so the project
  already says the owner. A value in a form can also be changed by a direct API
  call.
- **Every platform owned by `platform`.** Rejected: a dev team could not edit
  its own platform, or decide who uses it.
- **Dev as an environment of `atlas`.** Rejected: claims with different owners
  would share one namespace.
- **Kyverno writes the owner on the claim.** Rejected: the ingestor can already
  read it from the namespace. Argo CD would also see a difference from Git.

## Consequences

- To add a project, add its namespace file and add it to both create forms. To
  add a team, add its Group in the backstage role first.
- To change an owner, open a PR on the namespace file, then restart the
  Backstage pod. The ingestor does not update an entity it already knows.
- Claim entities move to the project's catalog namespace, for example
  `component:atlas/prd-vpc`. Without this, `team-a` and `team-b` claims with the
  same name would be one entity, and one owner would be wrong.
- Kyverno checks the format of the owner, not that the group exists. A wrong
  name shows as a missing relation in Backstage. The PR review must catch it.
- If Kyverno is down, changes to claims are refused until it is back. This
  includes the last step of a delete.
- Kyverno does not refuse an update to a claim that already broke the rule. So
  removing the owner of a project does not block its existing claims.
- Every kind in `platform.meridian.io` must be namespaced. A cluster-scoped
  kind has no project, so it needs its own owner rule (a new ADR) and another
  API group. See the kyverno role README.
- Promotion crosses projects: from a dev team's project to a prd project.
  platform-gitops ADR 0009 describes promotion inside one project. Revisit it
  with the app path.
- A user can still request into any project. The PR review decides. Who may
  request, who may deploy, and who approves come with permissions.
