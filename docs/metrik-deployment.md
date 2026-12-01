---
title: Deployment
weight: 30
---

# Deployment

Each app ships as a container image (built with [ko](https://ko.build)) and a Helm chart. The
repository has two environments:

- `dev` runs on a local [kind](https://kind.sigs.k8s.io) cluster, deployed with
  [Skaffold](https://skaffold.dev). Images are built on your machine and loaded straight onto its
  nodes, so no registry is involved.
- `prod` runs on a remote Kubernetes cluster and pulls signed images published to ghcr.io by the
  repository's `images` workflow, installed with plain `kubectl` and `helm` commands.

The image source is set in values files or install-time flags only. The same charts and values
files work with any registry. All commands run from the repository root.

## Prerequisites

- The tools of the [getting started](../README.md#getting-started) section (`mise install`).
- For `dev`: Docker (kind runs its nodes as containers).
- For `prod`: a kubeconfig context for the remote cluster, and read access to the registry.

## Local deployment (dev on kind)

> [!WARNING]
> kind is for demonstration only, never use it in production.

### 1. Create the cluster

```shell
kind create cluster --name dev --image kindest/node:v1.37.0 --wait 5m
```

### 2. Deploy

Skaffold builds both images with ko, loads them onto the kind nodes and installs both charts (the
Demo API and Metrik):

```shell
kubectx kind-dev
skaffold run -p dev
```

`-p dev` is required here: the `dev` profile only activates by itself on `skaffold dev` with the
`kind-dev` context, not on `skaffold run`.

Skaffold creates the namespaces `dev-demo-api` and `dev-metrik` without pod-security labels. Check
the result and read the logs:

```shell
kubectl get pods --all-namespaces | grep -E 'demo-api|metrik'
kubectl logs -n dev-metrik deploy/dev-metrik --follow
```

### 3. Inner loop

For fast iteration, Skaffold rebuilds and redeploys both charts on every change:

```shell
kubectx kind-dev
skaffold dev
```

Press `Ctrl+C` to stop; Skaffold removes what it deployed.

## Remote deployment (prod from a registry)

`prod` deploys released images from the repository's public ghcr.io packages. See
[Published images](#published-images) for how they are built and tagged.

### 1. Get a read credential (private packages only)

The ghcr.io packages are public: pulling them needs no credential, so skip this step and use
[mode c](#pull-credential-modes).

Images in private packages, for example published from a private fork, need a GitHub personal
access token **(classic)** with only the `read:packages` scope. GitHub Packages does not accept
fine-grained tokens for pulling images.

### 2. Create the namespaces

Create one namespace per app with the restricted pod-security level:

```shell
kubectl create namespace prod-demo-api
kubectl label namespace prod-demo-api \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=v1.35
kubectl create namespace prod-metrik
kubectl label namespace prod-metrik \
  pod-security.kubernetes.io/enforce=restricted \
  pod-security.kubernetes.io/enforce-version=v1.35
```

`v1.35` is the pinned pod-security version, which may be raised to the cluster's Kubernetes minor
version.

### 3. Pull credentials

Use one mode for both charts.

#### Pull-credential modes

| Mode | What you do | Effect |
| :--- | :--- | :--- |
| a (created) | Create a `registry-credentials` secret in each namespace (command below) and add `--set 'imagePullSecrets[0].name=registry-credentials'` to the install | The pods pull with the credential you created |
| b (existing) | Add `--set 'imagePullSecrets[0].name=<existing secret>'` to the install | The pods reference a pull secret that already exists in each namespace |
| c (none) | Add nothing | No pull secret: public images, or nodes that pull with their own cloud identity |

For mode a, run this once per namespace (`prod-demo-api`, then `prod-metrik`). The token is read
without echo (or from a key file with `REGISTRY_TOKEN=$(<key.json)`) and reaches `kubectl` only
through stdin: `printf` is a shell builtin, so the token is in no process argument and no history
entry. Replace `<user>` and `<server>` (see [Other registries](#other-registries)):

```shell
read -rs REGISTRY_TOKEN
auth=$(printf '%s:%s' '<user>' "${REGISTRY_TOKEN}" | base64 | tr -d '\n')
printf '{"auths":{"%s":{"auth":"%s"}}}' '<server>' "${auth}" |
  kubectl create secret generic registry-credentials --namespace prod-metrik \
    --type=kubernetes.io/dockerconfigjson --from-file=.dockerconfigjson=/dev/stdin
unset REGISTRY_TOKEN auth
```

### 4. Install

Install `demo-api` first: Metrik's prod checks call it. Add the `imagePullSecrets` flag of your
mode to each command (see the table above).

```shell
helm upgrade --install prod-demo-api apps/demo-api/deploy/chart/demo-api \
  --namespace prod-demo-api \
  --values apps/demo-api/configs/prod-values.yaml \
  --set image.repository=ghcr.io/pdemagny/demo-api \
  --set image.tag=0.1.0 \
  --wait --timeout 2m

helm upgrade --install prod-metrik apps/metrik/deploy/chart/metrik \
  --namespace prod-metrik \
  --values apps/metrik/configs/prod-values.yaml \
  --set image.repository=ghcr.io/pdemagny/metrik \
  --set image.tag=0.1.0 \
  --wait --timeout 2m
```

`image.tag` is a release (`X.Y.Z`) or a `main` build (`sha-<7 hex>`). To pin the exact image even
if a tag were ever moved, append its digest as `<tag>@sha256:<digest>`, found with:

```shell
crane digest ghcr.io/pdemagny/metrik:0.1.0
```

```shell
--set image.tag=0.1.0@sha256:<64 hex>
```

To use your own values, pass another `--values` file after the prod one and point its `checks` at
your own endpoints. To change checks later, update the values and run `helm upgrade --install`
again; Metrik reloads the mounted file without a restart (the kubelet refreshes ConfigMap mounts
after a short delay). Check the result:

```shell
kubectl get pods -n prod-metrik -o jsonpath='{.items[*].spec.containers[*].image}'
```

### Setting rules

- `image.repository` has no tag and no digest.
- `image.tag` is `X.Y.Z` or `sha-<7 hex>`, optionally followed by `@sha256:<64 hex>`.
- Use exactly one credential mode.

Nothing enforces these rules before the install until the operator exists.

### When it fails

- There is no pre-install validation: a wrong value is only caught when the pods start.
- An image that cannot be pulled, because of a wrong tag or bad credentials, fails `helm` after 2
  minutes. Inspect the pod events with `kubectl describe pod -n prod-metrik`.

## Published images

The `images` workflow (`.github/workflows/images.yaml`) builds both images with ko for
`linux/amd64` and `linux/arm64`:

| Event | Lint + test | Build | Push | Tags |
| :--- | :--- | :--- | :--- | :--- |
| Pull request | yes | yes | no | none |
| Push to `main` | yes, must pass | yes | yes | `sha-<7 hex>` |
| Release `vX.Y.Z` | no (reuses the `main` build) | no | tag only | `X.Y.Z`, same digest as `sha-<7 hex>` |

- Releases come from the release PR (see [Releases](metrik-contributing.md#releases)). Once
  `main` has published the commit that merges it, the `release` workflow
  (`.github/workflows/release.yaml`, called by `images`) tags it `vX.Y.Z` and adds the `X.Y.Z`
  tag to its signed images. A tag pushed by hand publishes nothing.
- There is **no `latest` tag**, and no other tag that moves. To try a release candidate, pin its
  commit's `sha-<7 hex>`.
- Image tags and chart versions are independent. Remote installs always set `image.tag`.
- All images are kept, so any `sha-<7 hex>` stays deployable.
- Tags named `sha256-<digest>.sig`, `.att` or `.sbom` are signatures, attestations and SBOMs
  attached to an image, not image tags.
- The packages are public. A new package starts private: after its first publish, set its
  visibility once in the package's settings on GitHub.

### Verify an image

Every image is signed keyless by the workflow, and carries signed SPDX SBOM attestations (on the
multi-platform index and on each platform image):

```shell
ID='https://github.com/pdemagny/metrik/.github/workflows/images.yaml@refs/heads/main'
ISSUER='https://token.actions.githubusercontent.com'
cosign verify --certificate-identity "$ID" --certificate-oidc-issuer "$ISSUER" \
  ghcr.io/pdemagny/metrik:0.1.0
cosign verify-attestation --type spdxjson \
  --certificate-identity "$ID" --certificate-oidc-issuer "$ISSUER" \
  ghcr.io/pdemagny/metrik:0.1.0
```

## Other registries

The charts do not depend on ghcr.io. To use another registry, push the images there with ko,
then change only `image.repository` and the credential inputs of the mode a command (`<server>`,
`<user>`, token). For example:

```shell
export KO_DOCKER_REPO=<registry prefix below>
(cd apps/metrik/ && ko build ./cmd/metrik --base-import-paths --platform=linux/amd64,linux/arm64 -t 0.1.0)
```

Signing is up to you there: the workflow only signs what it publishes to ghcr.io.

### Docker Hub

- **Repository**: `docker.io/<user>/metrik`, so `KO_DOCKER_REPO=docker.io/<user>`.
- **Mode a**: `<server>` is `https://index.docker.io/v1/`, `<user>` your username, and a read-only
  [access token](https://docs.docker.com/security/for-developers/access-tokens/) as the token.
  The token lasts until you revoke it.

### Google Artifact Registry

- **Repository**: `<region>-docker.pkg.dev/<project>/<repository>/metrik`.
- **Preferred, mode c**: on GKE, give the node service account (or the Workload Identity of the
  namespace) the *Artifact Registry Reader* role. No pull secret is needed.
- **Mode a**: `<server>` is `<region>-docker.pkg.dev`, `<user>` is `_json_key`, and a
  service-account JSON key as the token. The key lasts until it is deleted, so rotate it.

### Amazon ECR

- **Repository**: `<account>.dkr.ecr.<region>.amazonaws.com/metrik`.
- **Preferred, mode c**: on EKS, attach `AmazonEC2ContainerRegistryReadOnly` to the node role.
  No pull secret is needed.
- **Mode a only for short tests**: `<server>` is `<account>.dkr.ecr.<region>.amazonaws.com`,
  `<user>` is `AWS`, and the token comes from `aws ecr get-login-password`. **It expires after 12 hours**, after which new pods fail to pull.
  Nothing refreshes it automatically.

## The Helm chart

The chart is in `apps/metrik/deploy/chart/metrik`. It renders a Deployment, a ServiceAccount and,
optionally, a ConfigMap holding `metrik.yaml`. Mount that ConfigMap at `/config`, where Metrik
looks for its configuration (see [Configuration](metrik-configuration.md)).

### Values

| Value                    | Default        | Description                                                 |
| :----------------------- | :------------- | :---------------------------------------------------------- |
| `replicaCount`           | `1`            | Number of pods. Each replica runs every check.              |
| `image.repository`       | _empty_        | Image repository (required).                                |
| `image.tag`              | chart appVersion | Image tag.                                                |
| `image.pullPolicy`       | `IfNotPresent` | Image pull policy.                                          |
| `imagePullSecrets`       | `[]`           | Registry credentials.                                       |
| `command`                | `[]`           | Container command, for ko images `["/ko-app/metrik", "run"]`. |
| `configmap.create`       | `false`        | Create the ConfigMap from `configmap.data`.                 |
| `configmap.name`         | _empty_        | ConfigMap name; defaults to the release full name.          |
| `configmap.data`         | `null`         | Map of file name to content, e.g. `metrik.yaml`.            |
| `serviceAccount.create`  | `true`         | Create a ServiceAccount.                                    |
| `serviceAccount.automount` | `true`       | Automount the API token.                                    |
| `serviceAccount.annotations` / `.name` | `{}` / _empty_ | Annotations and name override.                |
| `podAnnotations`, `podLabels` | `{}`      | Extra pod metadata.                                         |
| `podSecurityContext`, `securityContext` | `{}` | Pod and container security contexts.               |
| `resources`              | `{}`           | Requests and limits.                                        |
| `livenessProbe`, `readinessProbe` | `{}`  | Kubernetes probes (Metrik exposes no port, leave unset).    |
| `volumes`, `volumeMounts` | `[]`          | Extra volumes, normally the ConfigMap mounted at `/config`. |
| `nodeSelector`, `tolerations`, `affinity` | `{}` / `[]` / `{}` | Scheduling.                      |
| `nameOverride`, `fullnameOverride` | _empty_ | Name overrides.                                          |

### Example values

This is `apps/metrik/configs/dev-values.yaml` (checks shortened): the ConfigMap is created by the
chart, mounted read-only, and the container is locked down.

```yaml
image:
  repository: kind.local/metrik
  tag: 0.1.0
command: ["/ko-app/metrik", "run"]
configmap:
  create: true
  data:
    metrik.yaml: |
      runInterval: "15s"
      maxConcurrent: 10
      checks:
        - name: "liveness ok"
          endpoint: "http://dev-demo-api.dev-demo-api.svc.cluster.local:8080/v1/.well-known/live"
volumes:
  - name: metrik-config
    configMap:
      name: dev-metrik # the release name, here <env>-<release>
volumeMounts:
  - name: metrik-config
    mountPath: "/config"
    readOnly: true
securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
  readOnlyRootFilesystem: true
  runAsNonRoot: true
  runAsUser: 1000
  seccompProfile:
    type: RuntimeDefault
resources:
  requests: { cpu: 5m, memory: 32M }
  limits: { memory: 32M }
```

> [!NOTE]
> The mounted ConfigMap name must match the one the chart creates: the release name, or
> `configmap.name` when set.

## Upgrading from the `api` names

The Demo API used to be deployed as `api`. If an environment predates the rename:

- **Names**: the release and namespace `<env>-api` are now `<env>-demo-api`, and the image
  `kind.local/api` is now `kind.local/demo-api`. Rebuild the image with the command from
  [Deploy](#2-deploy).
- **Address**: the Demo API now answers at
  `http://<env>-demo-api.<env>-demo-api.svc.cluster.local:8080`. Update any Metrik settings of
  your own that still point at `<env>-api.<env>-api`.
- **Leftovers**: remove what is left by hand:

  ```shell
  helm uninstall dev-api -n dev-api
  kubectl delete namespace dev-api
  ```

## Cleanup

Remove the prod releases, and the dev ones with Skaffold (or `Ctrl+C` after `skaffold dev`), then
the kind cluster:

```shell
helm uninstall prod-metrik -n prod-metrik
helm uninstall prod-demo-api -n prod-demo-api
skaffold delete -p dev
kind delete cluster --name dev
```

Deleting the prod namespaces (`kubectl delete namespace …`) is optional and also removes the pull
secrets.
