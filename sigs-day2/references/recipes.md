# Recipes

Host names and IPs below are placeholders.

## Contents
1. Add an operator to one cluster
2. Automatic sync
3. Create the namespace (and label it)
4. Default operators
5. Cluster name as a chart parameter
6. Values per site and env
7. Values per MCE
8. Exceptions for one cluster
9. OCP version pins
10. Other definition keys

## 1. Add an operator to one cluster

```yaml
# operators/keda/keda.yaml  (once)
repourl: https://git.example.internal/charts/keda-operator.git
targetRevision: "v2.14.1"
projectNamespace: openshift-keda
syncPolicy:
  syncOptions: [CreateNamespace=true]
```

Then create `sites/site1/prod/mces/mce-a/cluster-x/keda/keda.yaml`. Leave it empty, or put only what differs. Do not copy the whole definition: copies drift.

## 2. Automatic sync

```yaml
syncPolicy:
  automated:
    selfHeal: true   # revert manual changes on the cluster
    prune: true      # delete resources removed from git
  syncOptions:
    - CreateNamespace=true
    - ServerSideApply=true          # large CRDs
    - SkipDryRunOnMissingResource=true  # CR applied before its CRD exists
```

Turn it off for one cluster, in that cluster's `<op>.yaml` (non-default operators only; a default has no per-cluster definition):

```yaml
syncPolicy:
  automated: null
```

## 3. Create the namespace

```yaml
projectNamespace: scaleops-system
syncPolicy:
  managedNamespaceMetadata:
    labels:
      openshift.io/cluster-monitoring: "true"
  syncOptions: [CreateNamespace=true]
```

## 4. Default operators

Create `defaults/<type>/<op>/<op>.yaml` (may be empty). Types: `hosted-clusters`, `mces`, `upi`, `hub`.

It reaches the cluster folders already in this repo (MCE folders for `mces`), not clusters without one.

If only some clusters lack the operator and they differ in settings, adding an empty `<cluster>/<op>/<op>.yaml` to each is often safer than a default.

Moving an existing operator to a default:

1. Search `sites/**/<op>/` for that target type. Each folder must go, or it is a duplicate.
2. Check their definitions for anything a default cannot express per cluster, above all `oldConvention: true`: losing it renames the Helm release, and with `prune` resources can be recreated or orphaned.
3. Move their `values.yaml` to `defaults/<type>/<op>/values-<name>.yaml`.
4. Do it in one commit. Application names stay the same, so they are kept; removing first and adding later deletes them.
5. If `<op>/` was a cluster's only content, leave a `.gitkeep` in the cluster folder, or the cluster disappears.

## 5. Cluster name as a chart parameter

First ask whether the chart can read `.Values.global.cluster.name`: every non-hub app already gets it (the MCE name on in-cluster), with no config.

```yaml
# operators/<op>/<op>.yaml, or defaults/hosted-clusters/<op>/<op>.yaml
chartParameters:
  - name: clusterName
    value: '{{ .Values.cluster }}'
    forceString: true
```

Safe for in-cluster too (gives the MCE name instead of the literal `in-cluster`):

```yaml
    value: '{{ if eq .Values.cluster "in-cluster" }}{{ .Values.mce }}{{ else }}{{ .Values.cluster }}{{ end }}'
```

Strip a prefix, safe on in-cluster:

```yaml
    value: '{{ trimPrefix "cluster-" (ternary .Values.mce .Values.cluster (eq .Values.cluster "in-cluster")) }}'
```

## 6. Values per site and env

Preferred: files. Create as needed, later wins:

```
sites/values.yaml
sites/site1/values.yaml
sites/site1/prod/values.yaml
sites/site1/prep/values.yaml
```

```yaml
# sites/site1/prod/values.yaml
ako:
  ControllerSettings:
    controllerHost: "192.0.2.10"
```

These files reach every operator at that level. A third-party chart fixes its own key names, so search the other charts' values for the same top-level key before adding it. For the files to take effect, remove the same key from:

- `chartParameters` (operator, `ocp-versions/`, cluster definitions)
- `defaults/<type>/<op>/values*.yaml`, which override site files
- `<mce>/values.yaml`, `<cluster>/values.yaml`, `<cluster>/<op>/values.yaml`

Alternative: everything in one place.

```yaml
chartParameters:
  - name: ako.ControllerSettings.controllerHost
    value: '{{ get (dict "site1-prod" "192.0.2.10" "site1-prep" "192.0.2.50") (printf "%s-%s" .Values.site .Values.env) }}'
```

List **every** site and env the operator runs on: a missing entry silently yields an empty string that overwrites the value there, and no values file can override it.

## 7. Values per MCE

```yaml
# sites/site1/prod/mces/mce-a/values.yaml  -> all hosted clusters under mce-a, and in-cluster
trident:
  svm:
    managementLIF: "192.0.2.20"
```

(Key names depend on the chart.) `defaults/hosted-clusters/<op>/values-<mce>.yaml` does NOT work: for hosted clusters that suffix is the cluster name. UPI targets have no `.Values.mce`.

## 8. Exceptions for one cluster

- Non-default operator: `<cluster>/<op>/values.yaml`, or keys in `<cluster>/<op>/<op>.yaml`.
- Default operator: `defaults/<type>/<op>/values-<cluster>.yaml` (suffix is the MCE name for in-cluster) or `<cluster>/values.yaml`.
- A value set by a parameter: build the exception into the template:
  `'{{ get (dict "cluster-a" "5") .Values.cluster | default "3" }}'`

## 9. OCP version pins

```
operators/<op>/ocp-versions/4.20/<op>.yaml      # whole stream
operators/<op>/ocp-versions/4.20.18/<op>.yaml   # one release, wins
```

```yaml
targetRevision: "v4.20.13"
```

Default operators get these pins too: each cluster takes the version matching its OCP release. Keep the folders under `operators/<op>/` (`ocp-versions/` under `defaults/` is never read), and leave `targetRevision` out of `defaults/<type>/<op>/<op>.yaml`, because it overrides the pins. UPI needs a `version.yaml` in the cluster folder; hub and from-hub get no pins.

## 10. Other definition keys

```yaml
path: charts/my-operator            # chart sits in a subfolder
extraValuesFile: values/site1.yaml  # file inside the chart repo; lowest precedence; not templated
appname: my-fixed-name              # rename the Application
oldConvention: true                 # release name <cluster>-<group>-<op>; never flip on a live app
ignoreDifferences:
  - group: "*"
    kind: CustomResourceDefinition
    jsonPointers: [/spec/preserveUnknownFields]
```

Lists (`chartParameters`, `syncOptions`, `ignoreDifferences`) are replaced by a more specific file, not merged. Repeat the whole list.
