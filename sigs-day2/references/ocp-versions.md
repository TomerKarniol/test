# Versions per OpenShift release (`ocp-versions`)

One operator, a different chart version (or values) for each OCP release, chosen automatically per cluster. Works for per-cluster operators and for defaults.

## Layout

```
operators/lvmo-operator/
  lvmo-operator.yaml              # base definition
  values.yaml                     # base chart values
  ocp-versions/
    4.20/
      lvmo-operator.yaml          # any 4.20.x
      values.yaml                 # optional
    4.20.18/
      lvmo-operator.yaml          # exactly 4.20.18
```

The definition file is named `<op>.yaml`, the chart values file `values.yaml`. Each holds only what differs.

```yaml
# lvmo-operator.yaml
repourl: https://git.example.internal/charts/lvmo.git
targetRevision: "v4.16.8"
projectNamespace: openshift-storage
# ocp-versions/4.20/lvmo-operator.yaml
targetRevision: "v4.20.0"
# ocp-versions/4.20.18/lvmo-operator.yaml
targetRevision: "v4.20.13"
```

| Cluster version | Folders read | Result |
|---|---|---|
| 4.16.40 | base | v4.16.8 |
| 4.20.5 | base, 4.20 | v4.20.0 |
| 4.20.18 | base, 4.20, 4.20.18 | v4.20.13 |
| 4.22.8 | base (no 4.22 folder) | v4.16.8 |

## Where the version comes from

`mastertag`, cut at the first `-`: the day1 repo for MCEs (`version.yaml`) and hosted clusters (`hostedClusters/<name>.yaml`); `version.yaml` in the cluster folder for UPI, optional. Hub and from-hub apps get no version folders.

## Order

Definition: `operators/<op>` -> `ocp-versions/4.20` -> `ocp-versions/4.20.18` -> `defaults/<type>/<op>` -> cluster folder.
Chart values: base -> `4.20` -> `4.20.18` -> `sites/` -> `defaults/` -> MCE -> cluster -> parameters.

## Watch for

- **A `targetRevision` in a `defaults/` or cluster definition file beats the pin.** Leave it out there. Check this first when a cluster does not get the pinned version.
- Only `operators/<op>/ocp-versions/` is read. Under `defaults/` or `sites/` it is ignored.
- A release with no folder falls back to the base, silently. Before a cluster upgrade, check that the new release has a folder if it needs one.
- `chartParameters` in a version file replaces the whole list; repeat every entry.
- Quote versions: `"v4.20.0"`, `"2.20"`.
- After an upgrade the new pin is picked up automatically; without `syncPolicy.automated` the app waits as OutOfSync.
