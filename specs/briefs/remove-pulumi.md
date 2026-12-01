# Brief: Remove Pulumi from metrik; Helm charts become the deployable unit
- Size: small — ~20 tasks expected: delete one Go module, drop its references from CI/tooling/config, rewrite the deployment doc and touch four other docs and the constitution; no new dependency
- Short name: remove-pulumi
- Kind: feat
- Issue: #25

## Why
Metrik's deployment future is its Helm charts, and later a dedicated Kubernetes operator (its own
brief, not this one). The Pulumi program in `pulumi/` is an IaC layer the maintainer no longer
wants to carry: a third Go module to lint, test, renovate and keep in sync with the charts, plus a
Pulumi Cloud account as a prerequisite for anyone following the docs. Readers of the docs (the
maintainer and anyone deploying metrik) should be able to deploy with Helm alone.

## Today
- `pulumi/` is an independent Go module (~660 lines: `main.go`, `internal/stack`,
  `internal/utils`, `pkg/helm/release`, `Pulumi.yaml`, `Pulumi.dev.yaml`, `Pulumi.prod.yaml`).
  Per stack (`dev` on kind, `prod` on a remote cluster) it adds, on top of `helm install`:
  - a `<stack>-<ns>` namespace per release labelled `pod-security.kubernetes.io/enforce=restricted`
    (`pulumi/main.go:72-80`);
  - a `registry-credentials` pull secret built from an encrypted stack password (mode a), or a
    reference to an existing one (mode b), or none (mode c);
  - validation of image/tag/digest/credential settings before anything touches the cluster
    (`pulumi/internal/stack/config.go`);
  - a 2-minute release timeout.
- References outside `pulumi/`:
  - `.github/workflows/images.yaml:33` — `pulumi` in the module list of the `changes` job;
  - `.mise.toml` — the `pulumi` CLI pin (line 13) and `pulumi` in the default module lists of the
    `lint` and `test` tasks (lines 24, 36, plus the comment at 38);
  - `.golangci.yaml:87-101` — `github.com/pulumi` and `pulumi/...` package entries;
  - `.github/renovate.json5:40-45, 83-97` — the "pulumi program go modules" and "pulumi" groups;
  - `.github/SECURITY.md:18` — "the Pulumi program" in scope;
  - `README.md:12, 33-34`;
  - `docs/metrik-deployment.md` — the whole deployment flow (prerequisites, dev, prod, pull-credential
    modes, failure behaviour, "Using the chart without Pulumi", the `api`-rename upgrade notes,
    cleanup);
  - `docs/metrik-architecture.md:16, 85, 105-106`;
  - `docs/metrik-contributing.md:21` (`MODULES=pulumi` example);
  - `docs/metrik-roadmap.md:21` ("Helm charts and Pulumi deployment" under Delivered);
  - `.specify/memory/constitution.md` (version 1.3.0) — Pulumi is mandated as the deployment path
    and the only place registry/image/credentials may be set: line 11 (the IaC `pulumi/` as an
    independent module), 34, 62, 74 ("Go … for apps and IaC"), 80 ("IaC: Pulumi (Go)") and 81-84
    (the `dev` / `prod` "stack" wording and "MUST be set only in the Pulumi stack configuration").
- `apps/metrik/configs/prod-values.yaml:29` mounts a ConfigMap named `prod-metrik` (the release
  name Pulumi produced as `<stack>-<release>`); `dev-values.yaml` likewise expects `dev-metrik`.
- Already available without Pulumi: `skaffold.yaml` (profile `dev`, kube context `kind-dev`)
  builds both images with ko and installs both charts as `dev-demo-api` / `dev-metrik` in
  namespaces of the same name; the deployment doc already has a "Using the chart without Pulumi"
  section.

## Behaviour
- The `pulumi/` directory is gone, along with every reference to it in CI, mise tasks and tool
  pins, golangci-lint config, Renovate config and `SECURITY.md`.
- `mise run lint` and `mise run test` with no `MODULES` cover `apps/demo-api` and `apps/metrik`
  only; the `images` workflow's module list is `["apps/demo-api","apps/metrik"]`.
- `docs/metrik-deployment.md` deploys without Pulumi:
  - **Prerequisites**: no Pulumi Cloud account or `pulumi login`.
  - **Local (dev on kind)**: create the kind cluster, then Skaffold builds both images and
    installs both charts: `skaffold run -p dev` to deploy once, `skaffold dev` for the inner loop.
    The `dev` profile only auto-activates on `skaffold dev` with context `kind-dev`, hence the
    explicit `-p dev` for `run`; `skaffold.yaml` itself is not changed.
  - **Remote (prod from a registry)**: documented plain commands, per chart, with release and
    namespace names `prod-demo-api` and `prod-metrik` (what `prod-values.yaml` expects, e.g. the
    `prod-metrik` ConfigMap name):
    1. `kubectl create namespace` and `kubectl label namespace … pod-security.kubernetes.io/enforce=restricted`
       (and `enforce-version`), so the restricted PSA level stays documented;
    2. pull credentials as three modes, kept: (a) `kubectl create secret docker-registry
       registry-credentials …` then `--set imagePullSecrets[0].name=registry-credentials`,
       (b) reference an existing secret the same way, (c) nothing for public images / node identity;
    3. `helm upgrade --install … --values apps/<app>/configs/prod-values.yaml
       --set image.repository=… --set image.tag=… --wait --timeout 2m`. The chart has no
       `image.digest` value: the digest pin is documented as
       `--set image.tag=<tag>@sha256:<digest>`, the same form `skaffold.yaml` uses.
  - The doc lists the setting rules Pulumi used to validate (repository without tag or digest;
    tag `X.Y.Z` or `sha-<7 hex>`, optionally `@sha256:<64 hex>`; exactly one credential mode) and
    states that nothing enforces them before install until the operator exists.
  - The registry-specific sections (Docker Hub, Artifact Registry, ECR) keep their content but
    speak of values/flags and the `kubectl` secret command instead of stack keys.
  - "Using the chart without Pulumi" merges into the prod section (it is now the only way); the
    Pulumi bullet of "Upgrading from the `api` names" and the Pulumi part of "Cleanup" go away
    (cleanup becomes `helm uninstall` / `skaffold delete` + `kind delete cluster`).
- `README.md`, `docs/metrik-architecture.md` (module table, the deploy diagram, the image-source
  paragraph), `docs/metrik-contributing.md` (the `MODULES=` example uses an existing module) and
  `.github/SECURITY.md` describe Helm charts (and Skaffold for dev), not Pulumi.
- `docs/metrik-roadmap.md`: the Delivered line no longer claims a Pulumi deployment (e.g. "Helm
  charts, with an OpenAPI-described Demo API"). No new roadmap row.
- The constitution gets a MINOR amendment (via `speckit-constitution`, 1.3.0 → 1.4.0: principles
  are rewritten, not removed; sync-impact report updated), covering lines 11, 34, 62, 74, 80-84:
  - each deployable app MUST ship a Helm chart under `deploy/chart`; the chart is the deployable
    unit;
  - registry, image and pull credentials are set only in values files or install-time flags,
    never in application code or chart templates (keeps the charts registry-agnostic);
  - the IaC module and "IaC: Pulumi (Go)" clauses are dropped, "for apps and IaC" becomes "for
    apps", and the `dev` / `prod` environments are described without "stack" (kind with
    Skaffold; a remote cluster pulling from a registry).

## Out of scope
- The Kubernetes operator, and any mention of it in the constitution or roadmap (it gets its own
  brief later).
- Moving the removed Pulumi features into the charts (namespace/PSA, pull-secret creation, config
  validation): accepted as documented manual steps until the operator owns them.
- A "Moving off Pulumi" migration section: the only live stack is the maintainer's, cleaned up by
  hand.
- Historical `specs/001…005` and `CHANGELOG.md`: they record what was built at the time and stay
  untouched.
- Changes to the charts, values files, images workflow behaviour or `skaffold.yaml` (beyond what
  the docs need to reference it).

## Alternatives rejected
- Move the missing features into the charts (optional namespace + PSA, `imagePullSecret.create`)
  — Helm discourages charts owning their namespace, and the operator will own these; building
  them now means building them twice.
- Helmfile (or similar) as a one-for-one replacement of the Pulumi stacks — adds a new tool and a
  secrets plugin for a layer the operator will replace.
- A "Moving off Pulumi" doc section (`pulumi stack rm --force` then `helm upgrade` adopts the
  release) — nobody but the maintainer deploys through Pulumi.
- Naming the operator in the constitution — writes a not-yet-designed thing into governance.
- Adding a "Kubernetes operator" Planned row to the roadmap now — deferred to the operator's own
  brief.

## Acceptance
- `pulumi/` does not exist in the tree.
- `git grep -i pulumi -- ':!specs/' ':!CHANGELOG.md'` returns nothing.
- `mise run lint` and `mise run test` pass with no `MODULES` set and iterate over the two app
  modules only.
- The `images` workflow's `changes` job lists only `apps/demo-api` and `apps/metrik`; the
  workflow passes on the PR.
- `mise run docs` builds the site without errors or broken internal anchors to removed sections,
  and the deploy diagram in `docs/metrik-architecture.md` renders (Mermaid errors do not fail
  the Hugo build, so check the rendered page).
- On a kind cluster `kind-dev`, `skaffold run -p dev` deploys both charts and `skaffold dev`
  iterates, as documented.
- The prod commands in `docs/metrik-deployment.md` are copy-pasteable and consistent with the
  chart's values (`image.repository`, `image.tag` incl. the `tag@sha256:…` form,
  `imagePullSecrets`) and use release/namespace names `prod-demo-api` / `prod-metrik`, matching
  the ConfigMap name in `apps/metrik/configs/prod-values.yaml`.
- The constitution no longer mentions Pulumi, IaC or stacks, is at version 1.4.0 with an updated
  sync-impact report, and states the Helm-chart and values/flags rules above.

## Constraints / decisions already made
- Deployment paths after this change: Skaffold for dev, plain `helm` plus documented `kubectl`
  steps for prod. Nothing new is installed or added to `.mise.toml`.
- Pre-deploy config validation and enforced PSA namespaces become documented manual steps — an
  accepted gap until the operator.
- The uncommitted change to `pulumi/Pulumi.prod.yaml` in the maintainer's checkout (real cluster
  context, encrypted password) is deleted with the directory and must never be committed or copied
  into the docs.
- Not a breaking change for consumers: images, charts and their values are unchanged.
- Repo conventions (`AGENTS.md`): one logical change per commit, conventional commits, only
  task-related files staged.
