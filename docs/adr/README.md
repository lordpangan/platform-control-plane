# Architecture Decision Records

Short records of decisions that shaped this platform, and the alternatives we
rejected. Newest decisions get the next number. Don't rewrite history — if a
decision changes, add a new ADR that supersedes the old one.

| # | Decision | Status |
|---|----------|--------|
| [0001](./0001-two-repos-two-clusters.md) | Two repos, one GitOps repo with owner-split folders, two clusters | Accepted |
| [0002](./0002-backstage-front-door-repo-escape-hatch.md) | Backstage is the front door; the Git repo is the escape hatch | Accepted |
| [0003](./0003-kind-ansible-helm.md) | kind cluster; Ansible as source of truth; Helm for components | Accepted |
| [0004](./0004-opentofu-engine-in-crossplane.md) | OpenTofu as the IaC engine, run inside Crossplane (over native providers / Terraform) | Accepted |
| [0005](./0005-remote-state-s3-dynamodb-bootstrap.md) | Remote OpenTofu state in S3 + DynamoDB, via a one-time bootstrap | Accepted |
| [0006](./0006-scoped-iam-user-for-platform-identity.md) | A scoped IAM user for the platform (Crossplane) identity | Accepted |
| [0007](./0007-gitops-bootstrap-seed.md) | The GitOps bootstrap seam: a seed here, content in the GitOps repo | Accepted |
| [0008](./0008-argocd-health-check-for-crossplane-xrs.md) | Teach ArgoCD to read XR readiness with a Lua health check | Accepted |
| [0009](./0009-backstage-deployment.md) | How Backstage is deployed: in the brain, by Ansible, prebuilt image | Accepted (image part superseded by 0012) |
| [0010](./0010-own-the-backstage-templates.md) | Own the Backstage templates; turn off generated forms | Accepted |
| [0011](./0011-opentofu-runs-time-out-before-the-provider-kills-them.md) | OpenTofu runs time out before the provider kills them | Proposed |
| [0012](./0012-own-backstage-image.md) | Build our own Backstage image, in its own repo (`platform-portal`) | Accepted |
| [0013](./0013-github-sign-in.md) | GitHub sign-in, with the catalog as the allow list | Accepted |
| [0014](./0014-one-owner-per-project.md) | One owner per project, set on its namespace | Accepted |
| [0015](./0015-access-and-approval-framework.md) | Access and approval: documented, not enforced | Proposed |

> These are system-wide decisions, so they live in the control-plane repo.
> Repo-specific decisions live in that repo's own `docs/adr/`.
