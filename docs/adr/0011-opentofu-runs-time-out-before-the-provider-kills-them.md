# ADR 0011: OpenTofu runs time out before the provider kills them

- **Status:** Proposed
- **Date:** 2026-12-05

## Context

An EKS create takes 15 to 20 minutes. provider-opentofu kills any tofu run that
takes longer than `--timeout`, which defaults to 20m. The kill is a SIGKILL
(Go's `exec.CommandContext`), so tofu has no time to clean up.

Example: an EKS create reaches minute 20 and the provider kills tofu. Tofu does
not save its state. It does not release the lock in the DynamoDB table (ADR
0005). The next reconcile fails with "Error acquiring the state lock". The
cluster exists in AWS, but the state does not know about parts of it.

The provider also runs with `--max-reconcile-rate 1`, its default. One run at a
time serves all Workspaces.

## Decision

**Two layers of timeout. The tofu resource timeouts are shorter than the provider
kill, so tofu always gives up first.**

- The provider kill is 90m. Ansible sets it with a `DeploymentRuntimeConfig`
  (`ansible/roles/providers`, `engine_provider_timeout`).
- Each Composition sets a timeout on every slow resource, so tofu fails by
  itself. For EKS (platform-gitops `definitions/eks`): cluster 30m, vpc-cni addon
  10m, node group 20m, other addons 10m. The worst create path is 70m.
- When a resource timeout fires, tofu exits cleanly. It saves state and releases
  the lock. The next reconcile retries.

## Alternatives rejected

- **Only raise the provider timeout.** A hung run would still get a SIGKILL
  eventually, and it would hold the worker longer first.
- **Remove the timeout, or set it very high.** A hung apply would block the only
  reconcile worker for ever.
- **Patch the provider to send SIGTERM first.** Tofu would have time to save
  state. But we would then maintain a fork. Not ours to maintain.

## Consequences

- Rule for every new Composition: the sum of the resource timeouts on one apply
  path stays below the provider timeout (90m). Raise the provider timeout first
  if a path needs more.
- With one reconcile worker, a 70m run delays every other Workspace by up to that
  time. We accept this for now. Raising `--max-reconcile-rate` is a later option.
- The kill can still happen: a node restart or an OOM kill stops tofu without
  cleanup. The runbook is in
  [`ansible/roles/providers/README.md`](../../ansible/roles/providers/README.md).
- A tofu timeout does not delete what AWS already created. The next plan shows
  the difference.
