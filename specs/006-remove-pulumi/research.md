# Research: Remove Pulumi, Helm charts become the deployable unit

No `NEEDS CLARIFICATION` remained in the Technical Context. The items below record the decisions
taken while reading the code the spec touches, each checked against the repository on 2026-12-01.

## R1. What the Pulumi program did, and where each piece goes

- **Decision**: map every behaviour of `pulumi/main.go` and `pulumi/internal/stack/config.go` to a
  documented manual step in `docs/metrik-deployment.md`; nothing moves into the charts.
- **Rationale**: the brief rules out moving namespace/PSA, pull-secret creation or validation into
  the charts (Alternatives rejected). The mapping:

  | Pulumi behaviour | Source | Replacement |
  | :--- | :--- | :--- |
  | Namespace `<stack>-<ns>` labelled `pod-security.kubernetes.io/enforce=restricted`, `enforce-version=v1.35` | `main.go:72-80` | `kubectl create namespace` + `kubectl label namespace` (prod); Skaffold `createNamespace: true` (dev, unchanged) |
  | Pull secret `registry-credentials` from stack credentials (mode a) | `main.go:86-101`, `config.go` `DockerConfigJSON` | `kubectl create secret generic registry-credentials --type=kubernetes.io/dockerconfigjson`, config fed on stdin (R6) |
  | Reference to an existing secret (mode b) | `config.go` `Values` | `--set 'imagePullSecrets[0].name=<name>'` |
  | No secret (mode c) | `config.go` `ModeNone` | no flag |
  | `image.tag = tag@digest` when a digest is set | `config.go` `ImageTag` | `--set image.tag=<tag>@sha256:<digest>` |
  | Validation before any cluster change | `config.go` `Validate` | listed rules in the doc, with the statement that nothing enforces them before install |
  | 2-minute release timeout | `main.go:20` | `--wait --timeout 2m` |
  | Release name `<stack>-<name>` | `main.go:107` | release names `prod-demo-api`, `prod-metrik` written out |
- **Alternatives considered**: chart-owned namespace and `imagePullSecret.create`, Helmfile: both
  rejected in the brief.

## R2. Release and ConfigMap names stay compatible with the prod values

- **Decision**: the prod release and namespace names are `prod-demo-api` and `prod-metrik`.
- **Rationale**: `apps/metrik/configs/prod-values.yaml` mounts ConfigMap `prod-metrik` and its
  checks call `prod-demo-api.prod-demo-api.svc.cluster.local:8080`. The chart full name is the
  release name when it contains the chart name (`_helpers.tpl`), so release `prod-metrik` creates
  ConfigMap `prod-metrik`. Verified with `helm template prod-metrik … --values
  apps/metrik/configs/prod-values.yaml`: ServiceAccount, ConfigMap and Deployment are all named
  `prod-metrik`.
- **Alternatives considered**: other names would need a values change, which FR-016 forbids.

## R3. Digest pinning through `image.tag`

- **Decision**: document `--set image.tag=<tag>@sha256:<64 hex>`.
- **Rationale**: both charts render `{{ .Values.image.repository }}:{{ .Values.image.tag }}` and have
  no `image.digest` value; `skaffold.yaml` already uses `tag@digest`. Verified with `helm template`:
  the image renders as `ghcr.io/pdemagny/metrik:0.1.0@sha256:<digest>`.
- **Alternatives considered**: adding `image.digest` to the charts: out of scope (FR-016).

## R4. Helm 4 flags

- **Decision**: `helm upgrade --install <release> <chart> --namespace <ns> --values … --set … --wait
  --timeout 2m`, without `--create-namespace`.
- **Rationale**: the pinned Helm is 4.3.2. Its `--wait` alone selects the `watcher` strategy and waits
  up to `--timeout`, matching the Pulumi 2-minute bound. The namespace is created and labelled
  beforehand by `kubectl`, so `--create-namespace` would only hide a skipped step. `upgrade
  --install` makes the command rerunnable, which `helm install` is not.
- **Alternatives considered**: `--rollback-on-failure`: not part of the Pulumi behaviour, left out.

## R5. Shell quoting in copy-pasteable commands

- **Decision**: quote every `--set` argument that contains brackets:
  `--set 'imagePullSecrets[0].name=registry-credentials'`.
- **Rationale**: the project shell is zsh, where an unquoted `[0]` is a glob and fails with "no
  matches found". Quoting also works in bash.

## R6. Pull-secret creation without the token in shell history

- **Decision** (amended after design review D1): the doc reads the token with `read -rs
  REGISTRY_TOKEN` (or `REGISTRY_TOKEN=$(<key.json)` for a key file), builds
  `auth=$(printf '%s:%s' <user> "${REGISTRY_TOKEN}" | base64 | tr -d '\n')`, then pipes
  `printf '{"auths":{"%s":{"auth":"%s"}}}' <server> "${auth}"` into `kubectl create secret generic
  registry-credentials --namespace <ns> --type=kubernetes.io/dockerconfigjson
  --from-file=.dockerconfigjson=/dev/stdin`, and finally `unset REGISTRY_TOKEN auth`.
- **Rationale**: Pulumi kept the password encrypted in the stack. `kubectl create secret
  docker-registry --docker-password=…` puts the token in the process arguments (visible in `ps`)
  even when it comes from a variable. `printf` is a shell builtin in zsh and bash, and `base64` and
  `kubectl` read it on stdin, so the token is in no process argument and no history entry. The
  `auth` field (base64 of `user:token`) is what kubelet reads, and encoding it keeps tokens with
  quotes or newlines (Artifact Registry JSON keys) valid JSON. `tr -d '\n'` replaces the GNU-only
  `base64 -w0`. Verified with `--dry-run=client -o yaml`: a `kubernetes.io/dockerconfigjson` secret
  `registry-credentials` is rendered. Created once per namespace, since a pull secret is
  namespaced. No new tool.
- **Alternatives considered**: `kubectl create secret docker-registry --docker-password`: token in
  process arguments; a mode-0600 docker config file with `--from-file`: leaves the token on disk;
  a note only: weaker than avoiding the exposure at the same cost in lines.

## R7. Pod-security labels

- **Decision**: `pod-security.kubernetes.io/enforce=restricted` and
  `pod-security.kubernetes.io/enforce-version=v1.35`, as Pulumi set them.
- **Rationale**: keeps the enforced level and version identical for existing prod namespaces; a
  pinned version follows the project's no-floating-versions rule (`latest` is a valid PSA value but
  floats). The pin is independent of the cluster and of kubectl 1.37.3, so the doc says in one
  sentence that `v1.35` is the pinned pod-security version, which may be raised to the cluster's
  Kubernetes minor version (design review D2).

## R8. Local deployment with Skaffold

- **Decision**: `kind create cluster --name dev …` (unchanged), `kubectx kind-dev`, then
  `skaffold run -p dev` once or `skaffold dev` for the inner loop. `skaffold.yaml` is not changed.
- **Rationale**: the `dev` profile has `requiresAllActivations: true` with activations
  `kubeContext: kind-dev` and `command: dev`, so it auto-activates only on `skaffold dev` with that
  context; `skaffold run` must name it. The profile sets no `kubeContext` of its own, so Skaffold
  deploys to the current context: `kubectx kind-dev` stays. Skaffold side-loads images into kind
  for `kind-*` contexts, so `KO_DOCKER_REPO=kind.local` and the manual `ko build` lines go away.
  `skaffold delete -p dev` removes what `skaffold run -p dev` installed.

## R9. Docs build and anchors

- **Decision**: keep the headings other pages link to (`Local deployment (dev on kind)`, `Remote
  deployment (prod from a registry)`, `Pull-credential modes`, `Published images`, `Verify an
  image`); fix the in-page link `#2-build-and-deploy` used by "Upgrading from the `api` names".
- **Rationale**: incoming anchors found with `git grep`: `docs/metrik-architecture.md` →
  `#remote-deployment-prod-from-a-registry`, `docs/metrik-contributing.md` → `#published-images`,
  `.github/SECURITY.md` → `#verify-an-image`; in-page: `#published-images`,
  `#pull-credential-modes`, `#2-build-and-deploy`. The site mounts `README.md` and `docs/` (hugo.toml);
  a Mermaid syntax error does not fail `hugo`, so the rendered Delivery diagram is checked by eye.

## R10. Constitution amendment and the Sync Impact Report

- **Decision**: amend through the `speckit-constitution` steps (read
  `.claude/skills/speckit-constitution/SKILL.md` and follow them directly), MINOR 1.3.0 → 1.4.0. The
  Sync Impact Report is written at the top of the file for review, then removed before the
  `docs(constitution): …` commit as the Governance section requires; its content goes in the
  commit body.
- **Rationale**: the spec fixes the version and asks for an updated report; Governance ("committed
  … with the Sync Impact Report removed before commit") fixes what is committed. Both hold this way,
  as in the previous amendments (`f03220c` and earlier).
- **Alternatives considered**: committing the report: contradicts Governance.

## R11. Commit split

- **Decision**: three commits, in order:
  1. `docs(constitution): amend to v1.4.0 (helm charts as the deployable unit)`;
  2. `chore(deploy): remove the pulumi program` (directory, `.mise.toml`, `images.yaml`,
     `.golangci.yaml`, `renovate.json5`: lint and test break if the directory goes without the
     module lists);
  3. `docs(deploy): deploy with skaffold and helm` (deployment doc, README, architecture,
     contributing, roadmap, SECURITY.md).
- **Rationale**: one logical change each; the constitution comes first so the later commits comply
  with it. Not a breaking change (FR-016): no `!`.
