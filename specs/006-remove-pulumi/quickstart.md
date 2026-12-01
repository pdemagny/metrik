# Quickstart: validate the removal

All commands run from the worktree root. Tools come from `.mise.toml` (`mise install`); no other
tool is needed. Command shapes are in [contracts/deploy-commands.md](contracts/deploy-commands.md).

## 1. No Pulumi left (US3, SC-001, FR-001 to FR-005)

```shell
test ! -e pulumi && echo "pulumi/ gone"
git grep -il pulumi -- . ':!specs' ':!CHANGELOG.md'      # tracked files only (SC-001); expected: no output, exit 1
git status --short -- pulumi                              # expected: only deletions, no untracked leftovers
```

## 2. Lint and test cover two modules (US3, SC-002, FR-003)

```shell
mise run lint     # expected: "==> apps/demo-api", "==> apps/metrik", nothing else; exit 0
mise run test     # same two modules; exit 0
grep -n 'all=' .github/workflows/images.yaml   # expected: all='["apps/demo-api","apps/metrik"]'
```

The `images` workflow must pass on the PR (SC-003); since the change touches `.mise.toml`,
`.golangci.yaml` and `images.yaml`, the `changes` job lists both modules.

## 3. Charts and values unchanged (FR-016, FR-017)

```shell
git diff --stat origin/main -- apps/ skaffold.yaml specs/001* specs/002* specs/003* specs/004* specs/005* CHANGELOG.md
# expected: no output
```

## 4. Prod commands render as documented (US2, SC-006)

Without a cluster, render each chart with the documented flags:

```shell
helm template prod-metrik apps/metrik/deploy/chart/metrik --namespace prod-metrik \
  --values apps/metrik/configs/prod-values.yaml \
  --set image.repository=ghcr.io/pdemagny/metrik \
  --set image.tag=0.1.0@sha256:0000000000000000000000000000000000000000000000000000000000000000 \
  --set 'imagePullSecrets[0].name=registry-credentials'
```

Expected: ConfigMap, ServiceAccount and Deployment named `prod-metrik` (the ConfigMap mounted by
`prod-values.yaml`), image `ghcr.io/pdemagny/metrik:0.1.0@sha256:…`, `imagePullSecrets` with
`registry-credentials`. Repeat for `prod-demo-api`.

Mode a secret (FR-009), without a cluster: run the doc's mode-a block with a dummy token and
`--dry-run=client -o yaml` appended to the `kubectl` line. Expected: a Secret
`registry-credentials` of type `kubernetes.io/dockerconfigjson`; the doc's block contains no
`--docker-password` and no token literal, and ends with `unset REGISTRY_TOKEN auth`.

With a test cluster, copy-paste the doc's prod blocks as written (zsh): each namespace has
`pod-security.kubernetes.io/enforce=restricted` (`kubectl get ns prod-metrik --show-labels`),
`helm list -A` shows `prod-demo-api` and `prod-metrik` deployed, and the metrik pod is Running.

## 5. Local deploy (US1, SC-005)

On a fresh machine with Docker, follow only the doc's local section:

```shell
kind create cluster --name dev --image kindest/node:v1.37.0 --wait 5m
kubectx kind-dev
skaffold run -p dev
kubectl get pods -n dev-demo-api; kubectl get pods -n dev-metrik   # expected: Running
skaffold dev            # edit a file under apps/metrik: rebuild and redeploy happen; Ctrl+C
skaffold delete -p dev
kind delete cluster --name dev
```

The doc's prerequisites name no Pulumi account, login or CLI.

## 6. Docs site (US4, SC-004)

```shell
mise run docs     # expected: exit 0, no ERROR lines; read any WARN line about links
```

- Anchors: every `metrik-deployment.md#…` link (`git grep -n 'metrik-deployment.md#'`) and every
  in-page `](#…)` link of `docs/metrik-deployment.md` matches a heading `id` in
  `public/docs/metrik-deployment/index.html`.
- Diagram: `mise run docs:serve`, open the Architecture page, and check the Delivery diagram is
  drawn (a Mermaid error shows as text, it does not fail the build).

## 7. Constitution (SC-007, FR-015)

```shell
grep -n -i -E 'pulumi|iac|stack' .specify/memory/constitution.md   # expected: no output
grep -n 'Version' .specify/memory/constitution.md                  # expected: 1.4.0
```

Read principle V and the Environments line: Helm chart under `deploy/chart` as the deployable unit;
registry, image and pull credentials only in values files or install-time flags. No mention of an
operator.
