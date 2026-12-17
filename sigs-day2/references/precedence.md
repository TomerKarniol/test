# Precedence, variables, naming

Source of truth: `argocd-day2-platform/deploy/templates/deployApp.yaml` and `operators/templates/operators.yaml`. Re-read them if behaviour differs from this page. Later entries win; missing files are ignored.

## Definition files (`<op>.yaml`)

`operators/<op>` -> `ocp-versions/<stream>` -> `ocp-versions/<full>` -> `defaults/<type>/<op>` -> `<cluster folder>/<op>`

- `from-hub`: only `operators/<op>` and the from-hub folder.
- `hub`: only `operators/<op>` and `defaults/hub/<op>`.

## Chart values

| # | Hosted cluster / in-cluster | UPI |
|---|---|---|
| 1 | `extraValuesFile` (in chart repo) | same |
| 2 | `operators/<op>/values.yaml`, ocp-versions | same |
| 3 | `sites/`, `sites/<site>/`, `sites/<site>/<env>/` `values.yaml` | same |
| 4 | `defaults/{hosted-clusters or mces}/<op>/values.yaml`, `values-<env>`, `values-<name>` | `defaults/upi/<op>/...` |
| 5 | `<mce folder>/values.yaml` | `sites/<site>/<env>/upi/values.yaml` |
| 6 | `<cluster>/values.yaml`, `<cluster>/<op>/values.yaml` | same |
| 7 | parameters (`chartParameters`, `global.cluster.name`) | same |

`values-<name>`: cluster name for hosted and UPI, MCE name for in-cluster.

Hub: `extraValuesFile`, `sites/values.yaml`, `defaults/hub/values.yaml`, `operators/<op>/values.yaml`, `defaults/hub/<op>/values.yaml`. No parameters.

`from-hub` uses `defaults/mces/<op>/values*.yaml`, with the `from-hub` folder as the cluster folder.

## Template variables in chartParameters

| Variable | Hosted | in-cluster | UPI | from-hub |
|---|---|---|---|---|
| `.Values.cluster` | name | `in-cluster` | name | MCE name |
| `.Values.mce` | yes | yes | no | yes |
| `.Values.site`, `.env` | yes | yes | yes | yes |
| `.Values.ocpVersion` | yes | yes | if version.yaml | no |

`.group` and `.operator` are always available. Only `chartParameters.value` is templated.

## Naming and destination

- Application: `<group>-<cluster>-<op>-deploy` (override with `appname`).
- Release: the operator folder name.
- Destination: cluster registered under the folder name, namespace `projectNamespace`.
- Version: `mastertag` up to the first `-`, from the day1 repo (`sites/<site>/mces/<mce>/version.yaml` or `hostedClusters/<name>.yaml`); UPI reads an optional `version.yaml` in the cluster folder.
