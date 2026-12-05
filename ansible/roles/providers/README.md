# providers

Installs the Crossplane providers. The IaC engine is provider-opentofu.

The provider kills a tofu run that takes longer than `engine_provider_timeout`
(90m). Tofu resource timeouts in the Compositions are shorter, so tofu stops
first. See ADR 0011.

## A tofu run was killed: stuck state lock

Example: a node restarted in the middle of an EKS create. The Workspace now
fails on every reconcile.

**Spot it.** The Workspace condition (`kubectl describe workspace <name>`) shows
tofu's lock error. This is an example, not copied from a real run:

```
Error: Error acquiring the state lock
Lock Info:
  ID:        0b1c4a7e-...
  Operation: OperationTypeApply
```

Note the lock ID.

**Fix it.** You run every step.

1. Pause the Workspace, so no new run starts:
   `kubectl annotate workspace <name> -n <ns> crossplane.io/paused=true`
2. Find the work directory in the provider pod. It is `/tofu/<workspace UID>`
   (`XP_TF_DIR` sets the root; the provider joins it with the Workspace UID):
   `kubectl get workspace <name> -n <ns> -o jsonpath='{.metadata.uid}'`
3. Unlock from there:
   `kubectl exec -n crossplane-system <provider pod> -- sh -c 'cd /tofu/<uid> && tofu force-unlock -force <ID>'`
4. Unpause:
   `kubectl annotate workspace <name> -n <ns> crossplane.io/paused-`
5. Check the Workspace goes Ready: `kubectl get workspace <name> -n <ns>`.

Only unlock if no tofu process is running. Check with
`kubectl exec -n crossplane-system <provider pod> -- ps`.

**After a kill, the state can be behind reality.** The next plan shows the
difference. A resource that AWS created but the state does not know needs
`tofu import` (also you run it).
