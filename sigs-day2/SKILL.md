---
name: sigs-day2
description: How to work with the Day-2 GitOps platform (argocd-day2-platform) and its sig repos (sigs-ocp, sigs-block, any sigs/<group> repo) on OpenShift with Argo CD. Use this whenever the task touches a sig repo or the platform - adding or changing an operator, onboarding a hosted cluster, MCE or UPI cluster, defaults, chartParameters, per-site / per-env / per-MCE values, OCP version pins, sync policy, namespaces, or debugging why an Application is missing or has wrong values - even if the user only says "add keda to this cluster", "why is my value not applied", or names a path like sites/<site>/<env>/mces/... .
---

# Working with Day-2 sigs

A sig repo is pure configuration. The platform repo turns its folders into Argo CD Applications. So the job is almost always "put the right file in the right folder". Never edit the platform repo to solve a single sig's need.

```
hub: groups appset (one app per repo in the GitLab sigs group)
 ├─ upis/  -> UPI clusters (hub, openshift-gitops-upi)
 └─ mces/  -> AppProjects, defaults/hub/*, from-hub/*
      └─ per sites/<site>/<env>/mces/<mce>  (runs on that MCE)
           └─ clusters/  -> in-cluster + one app per hosted cluster folder
                └─ operators/  -> ApplicationSet: cluster folders + defaults
                     └─ deploy/  -> the Application for your operator chart
```

## Where things go

| Intent | Path |
|---|---|
| Describe an operator once | `operators/<op>/<op>.yaml`, `operators/<op>/values.yaml` |
| Pin per OCP version | `operators/<op>/ocp-versions/<4.20 or 4.20.18>/{<op>,values}.yaml` |
| One hosted cluster | `sites/<site>/<env>/mces/<mce>/<cluster>/<op>/` |
| The MCE itself | `sites/<site>/<env>/mces/<mce>/in-cluster/<op>/` |
| Onto the MCE, run by the hub | `sites/<site>/<env>/mces/<mce>/from-hub/<op>/` |
| UPI cluster | `sites/<site>/<env>/upi/<cluster>/<op>/` |
| Every target of a type *that this sig repo knows* | `defaults/{hosted-clusters,mces,upi,hub}/<op>/` |

Hosted and UPI clusters exist for a sig only if they have a folder in its repo (with at least one file). A default reaches those folders, not every cluster on the MCE; a new cluster still needs its folder. `defaults/mces` reaches every `mces/<mce>` folder.

## Two kinds of file, do not mix them

- **`<op>/<op>.yaml` - how to deploy.** Values for the platform's `deploy` chart. Keys read: `repourl`, `targetRevision`, `path`, `projectNamespace`, `syncPolicy`, `chartParameters`, `extraValuesFile`, `ignoreDifferences`, `appname`, `oldConvention`. Any other key is ignored silently.
- **`values*.yaml` - what the operator chart receives.** Chart values written into a definition file never reach the chart.

## Versions per OCP release

`operators/<op>/ocp-versions/<4.20 or 4.20.18>/` gives each cluster the chart version and values for its own OCP release, automatically, defaults included. Use it instead of setting `targetRevision` cluster by cluster. A `targetRevision` in a defaults or cluster file overrides it. Read `references/ocp-versions.md` before adding or debugging a pin.

## Prefer defaults

Whenever an operator can be a default, put it in `defaults/<type>/<op>/`. One folder is easier to keep right than a copy per cluster, and copies drift.

It can be a default when all of these hold:

- it belongs on every cluster folder of that type in this repo (every MCE folder for `mces`), now and for new ones;
- no cluster needs its own `syncPolicy`, `oldConvention` or other definition setting. Different versions per OCP release are fine (`operators/<op>/ocp-versions/`, applied automatically), and so are different chart values (`values-<name>.yaml`);
- existing per-cluster folders for it can be moved over safely (see recipes.md, section 4).

When a request names only some clusters, check what a default would add. If it would install on clusters that were not asked for, list them and ask before doing it; if the user declines, or one of the conditions fails, add it per cluster and say why it is not a default.

## Workflow for any change

1. Find the target folder and list what already applies: `operators/<op>/`, `defaults/*/<op>/`, the cluster folder, and `values.yaml` at site, env, MCE and cluster level.
2. For a new operator, check "Prefer defaults" first. For a value, change the narrowest level that covers the need. Narrow is not the same as winning: `defaults/` values override `sites/`, `sites/<site>/` and env files (see precedence.md).
3. Check that no `chartParameters` entry already sets the value. Parameters beat every values file.
4. Check the hard rules below.
5. Tell the user which clusters the change affects. A file in `operators/`, `defaults/` or `sites/` reaches many.

## Hard rules

- **Any directory under `defaults/<type>/` is a default**, even if it only holds `values-prod.yaml`. It deploys to every target of that type in the repo, and they cannot opt out.
- **Never give a default operator a folder under a cluster too**, including one holding only `values.yaml`. It generates the same Application name twice; the duplicate is rejected and stops updating (older Argo CD versions may fail the whole ApplicationSet). Use `defaults/<type>/<op>/values-<name>.yaml` or `<cluster>/values.yaml`.
- **A default operator still follows each cluster's OCP version.** `operators/<op>/ocp-versions/<version>/<op>.yaml` applies to it automatically, so `targetRevision` differs by version. Put these folders under `operators/`; `ocp-versions/` under `defaults/` is never read. Leave `targetRevision` out of the defaults file, or it overrides the pins. There is no override for one named cluster: if `syncPolicy`, `oldConvention` or a version must differ for one cluster alone, keep the operator per-cluster.
- **Never commit tokens or passwords in values files.** Point the chart at a Secret.
- **Quote `targetRevision`.** Unquoted `2.20` renders as `2.2`.
- **No automatic sync unless the definition has `syncPolicy.automated`.** The platform's own wrapper apps are automated; your operator's Application is not.
- **`CreateNamespace=true` needs `projectNamespace`.**
- Directory names: lowercase, digits, `-`, `.`, `_`; no spaces (CI rejects them). The hosted cluster folder name must equal the registered cluster name and the day1 `hostedClusters/<name>.yaml`, which supplies `mastertag`.
- Every referenced operator needs `operators/<op>/`, or `repourl:` in its own `<op>.yaml` (CI checks this).

## References

- `references/recipes.md` - copy-paste solutions: sync, namespaces, defaults, cluster name as a parameter, per site/env/MCE values, version pins. Read before writing YAML.
- `references/ocp-versions.md` - version folders per OCP release, with examples and fallbacks.
- `references/precedence.md` - exact file order per target type, template variables, destination and release naming. Read when a value is "not applied".
- `references/pitfalls.md` - traps found in real sig repos, plus how to render locally. Read when reviewing a repo or debugging.
