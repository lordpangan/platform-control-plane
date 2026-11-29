# ADR 0013 — GitHub sign-in, with the catalog as the allow list

- **Status:** Accepted
- **Date:** 2026-11-29

## Context

Backstage has one guest user. Everyone who opens the portal is the same
person. The next steps need to know who you are: a `team-a` developer may
request and edit only `team-a`'s VPC and EKS, and the platform team sees all.
Roles answer "what can you do". They need a login first, to answer "who are
you". With guest, there is no one to give a role to.

Example: you click "Sign in with GitHub". GitHub says you are `lordpangan`.
Backstage finds the catalog `User` named `lordpangan`, and its `memberOf`
says `platform`. A stranger, `octocat`, also passes GitHub's check, but no
`User` has that name, so Backstage refuses them.

## Decision

**GitHub is the only sign-in. A GitHub user gets in only if a catalog `User`
has the same name.**

- The portal image has a GitHub-only sign-in page and no guest provider
  (`platform-portal` 0.3.0).
- The resolver is the built-in `usernameMatchingUserEntityName`. We do not
  set `dangerouslyAllowSignInWithoutUserInCatalog`.
- Users and teams are written by hand in the `backstage-config` ConfigMap:
  groups `platform`, `team-a`, `team-b`, and one `User` per person. The GitHub
  account is personal, not an organization, so there is no org to import.
- Sign-in uses the login GitHub App (`AUTH_GITHUB_*`), the same login the
  edit form already uses. It is not `backstack`, the App that opens PRs.
  GitHub accepts the `http://localhost:7007` callback, so this works before
  Gateway API.
- PRs are still opened by the `backstack` App. Sign-in does not change who
  authors a PR.

## Alternatives rejected

- **Keep guest and add roles.** Rejected: every user is the same identity, so
  there is nothing to attach a role to.
- **Another identity provider** (Google, Okta, Keycloak). Rejected: a second
  account system to run, and only a GitHub login can later open PRs as the
  user. Everyone who approves a PR has a GitHub account anyway.
- **Import users from a GitHub organization.** Rejected for now: there is no
  organization. Revisit if the repos move to one.
- **Let anyone with GitHub sign in** (`dangerouslyAllowSignInWithoutUserInCatalog`).
  Rejected: then the catalog is not an allow list, and an unknown user has no
  team.

## Consequences

- Adding a person is a control-plane change and an Ansible run.
- The database is in memory. After a pod restart, open tabs fail until a
  reload; the browser cookie then signs the user back in.
- Sign-in alone does not limit what a user sees. Permissions stay off until
  tenant ownership and a permission policy are in place.
- The group `guests` stays, with no members, because platform-gitops
  templates and claims still name it as owner. It goes with tenant ownership.
- Backstage access does not control Kubernetes access. Per-tenant RBAC is a
  separate change.
