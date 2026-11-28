# ADR 0012 — Build our own Backstage image, in its own repo

- **Status:** Proposed
- **Date:** 2026-11-26
- **Changes:** the image part of [ADR 0009](./0009-backstage-deployment.md)
  (once accepted)

## Context

[ADR 0009](./0009-backstage-deployment.md) runs Backstage from a prebuilt image,
`ghcr.io/vrabbi/backstack-demo:0.0.3`. It has the TeraSky plugins built in. We
chose it because a Backstage build is heavy, and the image gave the same front
door on day one. That ADR also said to revisit the choice when a concrete need
came. Two now exist.

- **We do not control the image.** The version is 0.0.3. The source repo
  (`vrabbi/backstack`) no longer answers at its old URL. A plugin or Backstage
  upgrade is not ours to make.
- **Permissions are code.** Sign-in, tenant ownership and permission rules
  (ROADMAP) need a permission policy and a sign-in resolver. Both are TypeScript
  in the backend. The values file cannot hold them. They need our own image.

## Decision

**We build our own Backstage app and image, in a new repo, `platform-portal`.
The control plane keeps all config and deploys the image.**

- **Own repo.** A Backstage app is a TypeScript monorepo with its own
  dependencies, build and CI. It changes when Backstage or a plugin changes,
  not when the infra changes. Keeping it apart is normal practice. It also
  keeps the control plane's history and CI free of yarn and Docker builds.
- **Fresh app.** Made with `@backstage/create-app` on the current Backstage,
  with the new frontend system. It has the plugins we use today and no more.
  It needs Node 24: the latest Backstage supports Node 24.15+ or 26.13+, not
  Node 22. We do not copy backstack's source.
- **Parity first.** Version `0.1.0` behaves like today's image, on the same
  config. Permission policy and sign-in come after, as new releases.
- **Semver tags.** A git tag `vX.Y.Z` makes CI build the image and push
  `ghcr.io/lordpangan/platform-portal:X.Y.Z`. There is no `latest` and no
  sha tag.
  *(Amended 2026-11-28: see below.)* A minor release is a Backstage upgrade or a plugin added or removed.
  A patch is a fix. `1.0.0` is when sign-in and permissions land.
- **Public image.** The cluster pulls it with no pull secret. It holds no
  secret: config and credentials come in at runtime.
- **Config stays here.** The Helm values (`appConfig`) in this repo remain the
  real config. The `app-config.yaml` in `platform-portal` is for local
  `yarn start` only. We change the image with `backstage_image_tag`, and roll
  back by setting the old tag.

## Alternatives considered

- **Keep the backstack image.** No work. Rejected: it cannot hold a permission
  policy, we cannot upgrade it, and its source is gone.
- **A folder inside `platform-control-plane`.** One repo to clone. Rejected: a
  Node monorepo with its own lockfile and image build does not belong next to
  Ansible and Helm values. It would mix two release cycles and two CI setups.
- **Copy backstack's source.** A fast start. Rejected: it carries old versions
  and choices we did not make, and we would own code we do not understand. We
  use it only as a reference for how the TeraSky plugins plug in.
- **Tag images by git sha.** Easy to automate. Rejected: a sha says nothing
  about what changed, and `backstage_image_tag` is easier to read and roll back
  as `0.1.1`. Semver tags also show Backstage upgrades.

## Consequences

- We own Backstage upgrades. Each one is a PR in `platform-portal`: bump,
  build, tag, then change `backstage_image_tag`. Config keys can change between
  versions, so the values file may need edits at the same time.
- The release path has a new repo, a CI workflow and a public package to look
  after.
- Node 24 is a dev-time requirement for `platform-portal`, set in its
  `devbox.json`.
- The edit and create templates, the ingestor and the other config do not
  move. Only the image line in the Helm values changes.
- Permission policy and sign-in become normal code changes with tests, in the
  portal repo.

## Amendment (2026-11-28): automatic release on merge

The original text above stays as it was. One part changed: how a release
starts.

**Before.** A person created the git tag `vX.Y.Z` by hand. The tag made CI
push the image.

**Now.** Every merge to `main` makes a release by itself. CI picks the next
version, builds and pushes `ghcr.io/lordpangan/platform-portal:X.Y.Z`, and only
then creates the tag `vX.Y.Z` and a GitHub release.

- **Patch by default.** The PR labels `minor` and `major` choose a bigger bump.
  `major` wins if both are set. The first release is `0.1.0`.
- **Path deny list.** If a merge changes only files that cannot change the
  image (`*.md`, `docs/**`, `.github/**`, `devbox.json`, `devbox.lock`), CI
  skips the release. Those changes ship with the next one.
- **One release at a time.** A concurrency group stops two merges from picking
  the same version.
- **Tag after push.** If the image push fails, no tag exists, so the version is
  not used up.

**Why.** No one pushes to `main` directly. A manual tag step is easy to forget
or to put on the wrong commit.

**Rejected:**

- **A tag-triggered workflow.** CI would have to push the tag. A tag pushed with
  `GITHUB_TOKEN` does not start other workflows, so the image build would not run.
- **A `no-release` label.** A person must remember it. The path deny list does
  the same job with no action.
