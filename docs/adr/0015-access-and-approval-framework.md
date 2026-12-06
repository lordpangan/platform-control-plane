# ADR 0015: Access and approval: documented, not enforced

- **Status:** Proposed
- **Date:** 2026-12-05

## Context

Sign-in (ADR 0013) tells us who a user is. Ownership (ADR 0014) tells us whose
infra is whose. Two questions are left. What may each team do in the portal?
Who must approve a change in Git?

Example: `team-a` asks for a VPC in project `team-a`. It should see only its own
infra. It should not be able to ask for a VPC in `team-b`. The PR for the VPC
needs `platform` to approve. A change to a `team-b` workload needs `team-b` to
approve, even when `team-a` opens it.

The rules are clear. The setup today cannot enforce them:

- There is one personal GitHub account (`lordpangan`) and no GitHub
  organization. So there are no GitHub teams.
- There is no second approver.
- Backstage opens every PR as the `backstack` GitHub App. GitHub never sees
  the requester as the author, so its rule "an author cannot approve their own
  PR" never fires.
- Today `permission.enabled` is `false`. The `main` ruleset needs 0 approvals
  and code owner review is off. `CODEOWNERS` has one line.

## Decision

**Write the whole framework down in detail, and do not enforce it yet. Apply it
by following steps, when a trigger happens.**

Why not enforce now: with one account, enforcement protects nothing, and a demo
of it cannot be honest. A "team-a user" would be me, signed in as me, approving
my own bot PR. A rule that no one can break proves nothing.

**Triggers to apply:** a second real user, or the repos move to a GitHub
organization.

### Who can do what

| Action | `platform` | Owner team of a project (`team-a`) | Another team |
|---|---|---|---|
| See | everything | entities it owns, and the shared kinds | the shared kinds only |
| Crossplane and Kyverno status (read) | everything | its own claims, in the tabs | readable by a direct API call (accepted gap) |
| Request (create form) | any project | its own project | refused |
| Edit | any claim | claims in its own project | refused |
| Deploy a workload (future) | any cluster | its own cluster | only if on the cluster's allow list |
| Approve an infra PR | yes, every infra PR | no | no |
| Approve a workload PR (future) | its own workloads | its own workloads | its own workloads |

The shared kinds are `Template`, `API`, `Group`, `User`, `System` and
`Location`. The forms, the owner links and sign-in need them. `Component` and
`Resource` are not shared, because claims are those kinds.

Approval rules:

- **Infra** (`definitions/`, and every folder in `infra-requests/`, dev or prd):
  `platform` approves. A dev team's own VPC PR is approved by `platform` too.
- **Workloads** (future): the team that owns the workload approves. The change
  of `team-a` to its own workload needs a second `team-a` member. The change of
  `team-a` to a `team-b` workload needs `team-b`. A new workload file goes to
  the owner of the cluster it targets.

### How each rule is enforced, once on

1. **Portal permissions.** A policy module in `platform-portal`: `platform`
   may do everything. A team reads and edits only what it owns, and reads the
   shared kinds. Teams get the Crossplane and Kyverno views. Those plugins
   cannot check an owner, so another team's status is readable through the
   plugin API. Accepted: see Consequences.
2. **Request only into your own project.** A fixed list in a form cannot be
   filtered by a permission. So a scaffolder action, `meridian:check-project`,
   runs first in the create and edit templates. It fails when the user is not in
   the project's owner group (`platform` always passes). It reads the owner from
   the `terasky.backstage.io/owner` annotation on the project's namespace in the
   cluster (ADR 0014). No copy of the owner is kept in config.
3. **Approval.** `CODEOWNERS` lines route each PR to a GitHub team. The ruleset
   on `main` requires 1 approval and a code owner review.
4. **PRs as the user.** The scaffolder opens the PR with the signed-in user's
   GitHub token. Then GitHub blocks self-approval.
5. **Deploy allow list (future).** A `spec.deployers` field on the
   `XEKSCluster` claim lists the teams that may deploy to it. See below.

Backstage controls who can request. GitHub controls who can approve and merge.
Both must be on. A direct PR to Git skips Backstage. So Git approval is the
backstop.

### Deploy allow list (future)

Not built: there is no workload form yet. The proposal:

- By default, only the team that owns the EKS cluster and `platform` may deploy
  workloads to it.
- The owner may add teams. The claim carries them in its spec, for example:

  ```yaml
  # infra-requests/team-b/dev/eks.yaml
  spec:
    deployers: [team-a]
  ```

  The owner and `platform` need no entry. The field is optional, so the XRD
  change is additive. The Composition ignores it, so no AWS resource changes.
- A Kyverno policy on the workload claim enforces it. It finds the target
  cluster claim, reads `spec.deployers`, and refuses a workload whose team is
  not the owner, `platform` or on the list. Kyverno needs read access to
  `XEKSCluster` claims.
- The owner changes the list with the edit form, like any other spec field. The
  edit template's project check makes sure only the owner team asks. The PR
  touches `infra-requests/`, so `platform` approves it.
- The edit form takes its fields from the `API` entity in
  `definitions/eks/backstage-template.yaml`, a copy of the XRD spec. The field
  must be in that copy too. The edit replaces the whole spec, so a field
  missing from the copy is dropped on the next edit.
- Removing a team from the list does not remove its running workloads. Kyverno
  checks on create and update only. Removal needs a cleanup step.

### Order to apply

1. Sign-in. Done (ADR 0013).
2. PRs as the signed-in user.
3. `CODEOWNERS` and the stricter ruleset (needs the organization and teams).
4. Backstage permissions and `meridian:check-project`.
5. The deploy allow list, when the workload form exists.

The steps are written where the work happens:

- [platform-gitops README](https://github.com/lordpangan/platform-gitops/blob/main/README.md),
  "Approval (designed, not enforced)": organization, teams, `CODEOWNERS`,
  ruleset, and how to check it.
- [platform-portal README](https://github.com/lordpangan/platform-portal/blob/main/README.md),
  "Permissions (designed, off)": the policy code, the action code, the tests,
  the template changes, PRs as the user, and how to check it live.

## Alternatives rejected

- **Enforce now, with the personal account.** Rejected: nothing to protect, and
  no honest demo. It would also add a "second approver" that is me.
- **Keep the bot as author and add a CI check that the approver is not the
  requester.** Rejected: more code, easy to get wrong, and GitHub already has
  the rule when the user is the author.
- **Filter the project list with permissions.** Rejected: the `target` list is
  static form schema. Permissions cannot change it.
- **Check the project only in Kyverno or in the PR review.** Rejected as the
  only check: the user finds out late, and a human has to catch it. Kyverno
  stays as the check on owners (ADR 0014).
- **Read the project owner from the catalog.** Rejected: a project is a
  namespace, not a catalog entity, and a new project has no claim to read an
  owner from.
- **`CODEOWNERS` with person handles instead of teams.** Works with a second
  account and no organization. Rejected as the model, because owners are teams.
  It is a stopgap if the second person arrives first.
- **Argo CD `AppProject` destinations as the deploy check.** Rejected as the
  first choice: the destination lists would have to be generated from the
  claims. Kept as a second layer.
- **The allow list as an annotation on the cluster claim**
  (`meridian.io/deployers`). Rejected: the edit form (`update-claim`) writes
  only `spec`. An annotation would need a hand-made PR, which skips the project
  check, or a change to the shared edit template for one kind. An annotation
  also has no schema, so a typo is not caught.

## Consequences

- Nothing is enforced today. The CV and any demo must say "designed", not
  "enforced". The portal and the repos hold the full steps.
- The owner has one source: `namespace.yaml` in platform-gitops (ADR 0014).
  Argo CD syncs it to the namespace, and the action and the catalog both read
  it there. A project whose namespace does not exist yet, or has no owner, is
  refused, so it fails safe, not open.
- The guard depends on the Kubernetes API. If Backstage cannot read the
  namespace, the run fails.
- The Crossplane and Kyverno plugins use permissions with no owner check. The
  policy cannot limit them per entity. The entity page is hidden, but a direct
  call to the plugin backend is not checked by owner. So a team can read
  another team's status: the resource tree, Ready and Synced, and policy
  results. Accepted, because it is read-only and holds no secrets, and teams
  need these views for their own claims. The cluster-wide lists stay denied.
  Revisit if status data becomes sensitive or the plugins add an owner check.
- The policy refuses everything it does not list, for teams. A page may break on
  the first live check. The fix is one explicit rule.
- The guard knows groups by `memberOf` and the user's relations. It does not
  follow a group inside a group.
- A team of one cannot approve its own work. `platform` needs two members.
- The workload layout (`app-requests/<project>/<env>/<service>.yaml`, one
  `CODEOWNERS` line per file) and the deploy allow list are proposals. They need
  the workload form first, and may change when it is designed.
- If PRs open as the user, the user needs write access to the repo. Whether the
  login GitHub App's token can open the PR is not tested. The portal README
  lists what to check.
