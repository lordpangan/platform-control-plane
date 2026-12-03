# kyverno

Installs Kyverno with Helm, then applies our policies from `files/policies/`.

| Policy | What it refuses |
|---|---|
| `require-project-owner` | A claim (`platform.meridian.io`) in a namespace with no owner, and a claim that sets its own owner (ADR 0014). |

Example: you create an `XNetwork` in `default`. That namespace has no
`terasky.backstage.io/owner`, so Kyverno denies it. In `team-a` it passes.

The check runs on create and update, not while a claim is being deleted. It
does not refuse an update to a claim that already broke the rule. It
checks the format `group:default/<team>`, not that the group exists.

## Test a policy

Offline, from `~/Documents/platform-engineer` (the shared devbox has the
Kyverno CLI):

```sh
devbox run -- kyverno test $PWD/platform-control-plane/ansible/roles/kyverno/tests
```

`tests/values.yaml` stands in for the namespace lookup.

## Turn a policy off

If the policy blocks something it should not, delete it on the cluster:
`kubectl delete clusterpolicy require-project-owner`. The next run of this role
puts it back.
