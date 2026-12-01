# Data model: Remove Pulumi, Helm charts become the deployable unit

No code or stored data changes. The entities are the deployment concepts the docs and the
constitution describe after the change.

## Deployable unit

A Helm chart under an app's `deploy/chart`.

| App | Chart path | Values files |
| :--- | :--- | :--- |
| demo-api | `apps/demo-api/deploy/chart/demo-api` | `apps/demo-api/configs/dev-values.yaml`, `prod-values.yaml` |
| metrik | `apps/metrik/deploy/chart/metrik` | `apps/metrik/configs/dev-values.yaml`, `prod-values.yaml` |

Settings used by the deployment doc (unchanged chart values):

| Value | Set by | Notes |
| :--- | :--- | :--- |
| `image.repository` | `--set` (prod), Skaffold (dev) | no tag or digest in it |
| `image.tag` | `--set` (prod), Skaffold (dev) | `X.Y.Z` or `sha-<7 hex>`, optionally `@sha256:<64 hex>` |
| `imagePullSecrets[0].name` | `--set` (prod, modes a and b) | `registry-credentials` in mode a |

Rule: registry, image and pull credentials are set only in values files or install-time flags,
never in application code or chart templates.

## Environment

| Name | Cluster | Deployed with | Release / namespace names | Image source |
| :--- | :--- | :--- | :--- | :--- |
| `dev` | local kind, context `kind-dev` | Skaffold profile `dev` | `dev-demo-api`, `dev-metrik` (same namespace) | built by Skaffold with ko, loaded onto the kind nodes |
| `prod` | remote, operator's context | `kubectl` + `helm upgrade --install` | `prod-demo-api`, `prod-metrik` (same namespace) | registry (ghcr.io by default) |

The names are fixed by the values files: `prod-values.yaml` mounts ConfigMap `prod-metrik` and calls
`prod-demo-api.prod-demo-api.svc`; `dev-values.yaml` expects `dev-metrik` and `dev-demo-api`.
The word "stack" is no longer used.

## Pull credential mode

Exactly one per environment, the same for both releases.

| Mode | Steps | Install flag |
| :--- | :--- | :--- |
| a (created) | `kubernetes.io/dockerconfigjson` secret `registry-credentials` in each namespace, token fed to `kubectl` through stdin only (FR-009) | `--set 'imagePullSecrets[0].name=registry-credentials'` |
| b (existing) | none; the secret already exists in each namespace | `--set 'imagePullSecrets[0].name=<name>'` |
| c (none) | none: public images, or nodes pulling with their own identity | none |

## Setting rules (documented, not enforced)

Previously checked by `pulumi/internal/stack/config.go` before any cluster change; after this
change listed in the deployment doc only, with the statement that nothing enforces them before
install until the operator exists:

- `image.repository` has no tag or digest;
- `image.tag` is `X.Y.Z` or `sha-<7 hex>`, optionally followed by `@sha256:<64 hex>`;
- exactly one pull credential mode: the three mode-a inputs (server, username, token) together,
  or an existing secret name, or neither.
