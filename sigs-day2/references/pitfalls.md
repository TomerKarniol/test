# Pitfalls

## Seen in real sig repos (December 2026; re-check before reporting as current)

| Trap | Effect | Fix |
|---|---|---|
| `preserveResources`, `preserveResourcesOnDeletion`, `name`, `project`, `releaseName` in definitions | ignored by the platform; "preserve" protects nothing | remove |
| `PrunePropgagtionPolicy` | option ignored | `PrunePropagationPolicy` |
| `SkipDryRunMissingResource` | option ignored | `SkipDryRunOnMissingResource` |
| chart values inside `<op>.yaml` | never reach the chart | move to `values.yaml` |
| `values.yaml` repeating the cluster folder name | drift, copy-paste errors | one `chartParameters` entry |
| `trimPrefix "cluster-" .Values.cluster` used on in-cluster | every MCE gets the literal `in-cluster`; storage prefixes collide | use `.Values.mce` for in-cluster. First check existing volumes, what renaming SDCs does on the array, and name length limits |
| tokens, API keys, bind passwords in `values*.yaml` | readable by anyone with repo access, and kept in git history | rotate, move to a Secret |
| same operator in `defaults/` and a cluster folder | duplicate Application name | keep one |

## Why is my value not applied?

1. A `chartParameters` entry (or `global.cluster.name`) sets the same key.
2. A more specific values file sets it (see precedence.md).
3. It is in `<op>.yaml` instead of `values.yaml`, or the reverse.
4. The key path does not match the chart (subcharts need their top-level key).
5. The app has not synced: no `syncPolicy.automated`.

## Why is my Application missing?

1. The folder has no file (git drops empty folders; add `.gitkeep` or `<op>.yaml`).
2. Duplicate name: check the ApplicationSet status conditions.
3. Bad directory name (uppercase, space).
4. Hosted cluster or MCE has no day1 version file: `mastertag missing`.
5. The operator has no `repourl` anywhere.

## Render locally

Offline and read-only. Copy the chart out first: stray `:Zone.Identifier` files from Windows downloads break `helm template`.

```sh
tmp=$(mktemp -d)
cp -r argocd-day2-platform/deploy "$tmp/"
find "$tmp" -name '*Zone.Identifier' -delete
helm template x "$tmp/deploy" \
  -f <sig>/operators/<op>/<op>.yaml -f <sig>/<cluster folder>/<op>/<op>.yaml \
  --set group=<group>,operator=<op>,cluster=<cluster>,mce=<mce>,site=<site>,env=<env>,mcePath=<mce folder>,clusterPath=<cluster folder>
rm -rf "$tmp"
```

Add `-f` for ocp-versions and defaults definitions in precedence order. The output shows parameters and the values file list; it does not merge the chart values.

In a sig repo, the CI checks run locally too: `sh <platform>/ci/path-lint.sh` and `sh <platform>/ci/check-operator-refs.sh` from the repo root.
