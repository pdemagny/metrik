# Implementation Plan: Remove Pulumi, Helm charts become the deployable unit

**Branch**: `remove-pulumi` | **Date**: 2026-12-01 | **Spec**: [spec.md](spec.md) | **Issue**: #25

**Input**: Feature specification from `specs/006-remove-pulumi/spec.md`

## Summary

Delete the `pulumi/` Go module and every reference to it (mise tasks and pin, `images` workflow,
golangci-lint, Renovate, `SECURITY.md`), rewrite `docs/metrik-deployment.md` so dev deploys with
Skaffold and prod with documented `kubectl` + `helm upgrade --install` commands, update the README,
architecture, contributing and roadmap docs, and amend the constitution to 1.4.0 with the Helm
chart as the deployable unit. Charts, values files, `skaffold.yaml` and image builds do not change.
Every Pulumi behaviour maps to a documented manual step (research R1).

## Technical Context

**Language/Version**: Go 1.27.4 (unchanged, `.mise.toml`); Markdown docs; YAML/JSON5 config

**Primary Dependencies**: none added. Removed: the `pulumi/` module's Pulumi SDKs and the `pulumi`
CLI pin. Used by the docs: Helm 4.3.2, kubectl 1.37.3, Skaffold 2.25.0, kind 0.33.0, kubectx
0.11.0, crane 0.22.1 (all already pinned)

**Storage**: N/A

**Testing**: the SC-001 check is defined on tracked files only, `git grep -il pulumi -- .
':!specs' ':!CHANGELOG.md'` (expected: no output), so untracked state such as
`.specify/feature.json` and `.git` never count; `mise run lint`, `mise run test` (two modules),
`helm template` renders of the documented prod flags, a `kubectl --dry-run=client` render of the
mode-a secret command, `mise run docs` (Hugo), manual kind run; see [quickstart.md](quickstart.md)

**Target Platform**: Kubernetes (kind for dev, any remote cluster for prod)

**Project Type**: two Go apps + Helm charts + docs site (repository maintenance change)

**Performance Goals**: N/A

**Constraints**: no new tool or dependency; `skaffold.yaml`, charts, values files, image workflow
behaviour, `specs/001…005` and `CHANGELOG.md` untouched; zsh-safe, copy-pasteable commands; no
secret from the maintainer's local `pulumi/Pulumi.prod.yaml` edit ever committed or copied

**Scale/Scope**: ~13 tracked files edited, one directory deleted, 3 commits

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Checked against v1.3.0 (before) and the v1.4.0 text this change writes (after).

| Principle / section | Before (v1.3.0) | After (v1.4.0) |
| :--- | :--- | :--- |
| I. Simplicity First | Pass: removes a module and a tool, adds nothing. Line 11 names `pulumi/`; amended. | Pass |
| II. Configuration Over Code | Line 34 names the Pulumi stack file as the place for environment values; amended to values files or install-time flags. | Pass: prod image settings are `--set` flags, never in code or templates |
| III. Observable by Default | N/A | N/A |
| IV. Resilient, Bounded Checking | N/A | N/A |
| V. Declarative, Reproducible Delivery | **Conflict**: "deployed through Pulumi stacks; manual `kubectl apply`/`helm install` MUST NOT be the deployment path". Resolved by the amendment in this same change (see Complexity Tracking). | Pass: chart under `deploy/chart` is the deployable unit; values files in the repo keep dev and prod reproducible; ko, non-root and mise pins unchanged |
| Tech & Deployment Constraints | Lines 74, 80-84 name IaC/Pulumi/stacks; amended. README rule: README updated in the same change. | Pass |
| Workflow & Quality Gates | Lint and test must pass in every touched module: the two app modules are untouched in code, both still run. Conventional, single-author commits. | Pass |
| Governance | Amendment via the constitution workflow, MINOR per the spec; Sync Impact Report removed before the `docs(constitution)` commit (R10). | Pass |

Post-design re-check: pass. No new dependency, service, permission or exposure.

## Project Structure

### Documentation (this feature)

```text
specs/006-remove-pulumi/
├── spec.md
├── plan.md                      # this file
├── research.md                  # R1-R11 decisions
├── data-model.md                # deployable unit, environment, pull credential mode, setting rules
├── quickstart.md                # validation guide
├── contracts/
│   └── deploy-commands.md       # command shapes the deployment doc must contain
└── tasks.md                     # next phase
```

### Source Code (repository root)

```text
pulumi/                          # DELETED (git rm -r; then check no untracked leftovers)
.mise.toml                       # drop pulumi pin (l.13); module lists l.24, l.36 -> "apps/demo-api apps/metrik"; reword l.38-39 comment without pulumi
.github/workflows/images.yaml    # l.33 all='["apps/demo-api","apps/metrik"]'
.golangci.yaml                   # depguard allow: drop github.com/pulumi and the 3 pulumi/... entries
.github/renovate.json5           # drop "pulumi program go modules" rule (l.39-47) and both "pulumi" group rules (l.82-97)
.github/SECURITY.md              # scope: "the metrik application, its Helm chart and the images ..."
.specify/memory/constitution.md  # 1.3.0 -> 1.4.0 (see Constitution amendment)
README.md                        # l.12 and the "Deployment included" bullet
docs/metrik-deployment.md        # rewritten deployment flow (see Deployment doc)
docs/metrik-architecture.md      # module table, Delivery diagram, image-source paragraph
docs/metrik-contributing.md      # MODULES=apps/metrik mise run lint
docs/metrik-roadmap.md           # Delivered: "Helm charts, with an OpenAPI-described Demo API"
```

**Structure Decision**: no new files outside the feature directory. Unchanged on purpose:
`skaffold.yaml`, `apps/**` (charts, values, code), `specs/001…005`, `CHANGELOG.md`, workflow
logic other than the module list.

## Design

### Removal (FR-001 to FR-005)

- `git rm -r pulumi` in the worktree, then `git status --short -- pulumi` must show deletions
  only; remove any untracked leftover with `command rm -rf`. The maintainer's uncommitted
  `Pulumi.prod.yaml` edit lives in the main checkout only: never read, copy or commit it.
- `.mise.toml` test comment becomes: "Only packages with tests: `./...` would also build every
  untested package with -race, which lint already type-checks."
- Renovate: after removal the "Groups across managers" comment still heads the `ci` rule, keep it.
- `images.yaml`: only the `all=` literal changes; `shared` and the jq logic stay.

### Deployment doc (FR-006 to FR-013)

Outline of the new `docs/metrik-deployment.md` (command shapes in
[contracts/deploy-commands.md](contracts/deploy-commands.md)):

1. Intro: ko image + Helm chart per app; `dev` (kind, Skaffold) and `prod` (remote cluster,
   registry); "environment" replaces "stack"; the image source is set in values files or
   install-time flags, so the same charts work with any registry.
2. **Prerequisites**: tools from getting started; Docker for dev; kube context and registry read
   access for prod. No Pulumi.
3. **Local deployment (dev on kind)**: `### 1. Create the cluster` (unchanged command),
   `### 2. Deploy` (`kubectx kind-dev`, `skaffold run -p dev`, why `-p dev` is explicit: the profile
   only auto-activates on `skaffold dev` with context `kind-dev`; Skaffold builds with ko and loads
   images onto the kind nodes; namespaces `dev-demo-api`/`dev-metrik` are created by Skaffold
   without pod-security labels), check pods and logs, `### 3. Inner loop` (`skaffold dev`, Ctrl+C
   removes it). The former "Inner loop with Skaffold" section merges here.
4. **Remote deployment (prod from a registry)** (heading kept for the architecture link):
   `### 1. Get a read credential (private packages only)` (kept); `### 2. Create the namespaces`;
   `### 3. Pull credentials` with `#### Pull-credential modes` table (a, b, c; heading text kept so
   `#pull-credential-modes` resolves); `### 4. Install` with both `helm upgrade --install` blocks
   written out, demo-api first, digest pin `image.tag=<tag>@sha256:<digest>` and `crane digest`;
   `### Setting rules` (the three rules, "nothing enforces them before install until the operator
   exists" — this is the spec's wording about the gap, the operator is not otherwise described);
   `### When it fails` (no pre-install validation; an unpullable image fails `helm` after 2 minutes
   naming the release; `kubectl describe pod -n prod-metrik`). The old "Using the chart without
   Pulumi" content (custom values file, `helm upgrade` to change checks, live reload) merges into
   step 4.
5. **Published images**, **Verify an image**: unchanged except "Stacks that pull from a registry
   always set the image tag" → remote installs always set `image.tag`.
6. **Other registries**: "The charts do not depend on ghcr.io"; Docker Hub, Artifact Registry and
   ECR keep their content, mode a expressed as the server, username and token fed to the mode-a
   secret command, plus the `image.repository` value (contract table).
7. **The Helm chart**: values table and example unchanged; the example comment `# the release
   name, here <stack>-<release>` becomes `<env>-<release>` in the doc copy only (the values file
   itself is not touched).
8. **Upgrading from the `api` names**: `<stack>` → `<env>`; the image is rebuilt by
   [Deploy](#2-deploy); Pulumi bullet removed; manual `helm uninstall dev-api` kept.
9. **Cleanup**: `helm uninstall` (prod) or `skaffold delete -p dev`, then `kind delete cluster
   --name dev`.

Every bracketed `--set` is single-quoted (zsh, R5). Mode a (FR-009, R6): the token is read with
`read -rs` (or from a key file with `$(<key.json)`), turned into the `auth` field by piping
`user:token` through `base64`, and the `.dockerconfigjson` is piped by the shell builtin `printf`
into `kubectl create secret generic registry-credentials --type=kubernetes.io/dockerconfigjson
--from-file=.dockerconfigjson=/dev/stdin`, so the token is never a process argument nor in
history; the variables are unset afterwards. Pod-security version `v1.35` (R7): the doc states, in
one sentence next to the label command, that `v1.35` is the pinned pod-security version, which may be
raised to the cluster's Kubernetes minor version, so a reader does not copy a stale value.

### Other docs (FR-014)

- **README** l.12: "It ships with a Demo API to monitor and Helm charts to deploy everything to
  Kubernetes." "Deployment included": a Helm chart per application (the deployable unit), ko images
  published signed to ghcr.io by CI, a Skaffold loop for `dev` on local kind, and documented Helm
  commands for `prod` (any cluster, any registry).
- **Architecture**: module table row `pulumi/` replaced by `apps/*/deploy/chart` (Helm chart of
  each app, the deployable unit; values in `apps/*/configs`). Delivery diagram: the `Stack` node is
  replaced by two nodes, `Skaffold["skaffold run / dev"] -->|dev| Release` and
  `Helm["helm upgrade --install"] -->|prod| Release`; the `NS` node label becomes
  "Namespace<br/>(prod: pod security restricted)". Image-source paragraph: `dev` uses the image
  Skaffold builds and loads into kind, `prod` sets a registry image and pull credentials as
  install-time flags (link `#remote-deployment-prod-from-a-registry` kept); the following Skaffold
  paragraph folds into it.
- **Contributing**: `MODULES=apps/metrik mise run lint   # only the listed modules`.
- **Roadmap**: Delivered line "Helm charts, with an OpenAPI-described Demo API"; no row added, no
  operator.
- **SECURITY.md**: scope drops "the Pulumi program".

### Constitution amendment (FR-015)

Follow `.claude/skills/speckit-constitution/SKILL.md` directly (Skill tool unavailable), MINOR
1.3.0 → 1.4.0, Last Amended = date of the amendment. Intended text:

- I, l.11: "Each app (`apps/demo-api`, `apps/metrik`) remains an independent Go module; shared code
  across them MUST NOT be introduced without an amendment-level justification."
- II, l.33-34: "Environment-specific values (dev/prod) MUST live in `configs/*-values.yaml` or
  install-time flags, not in application code or chart templates."
- V, l.62-63: "Each deployable app MUST ship a Helm chart under `deploy/chart`; the chart is the
  deployable unit, installed with the values file of its environment."
- l.74: "Language: Go (version pinned in `.mise.toml`) for apps."
- l.80: "Packaging: `ko` images, Helm charts; orchestration: Kubernetes."
- l.81-84: "Environments: `dev` runs on a local kind cluster, deployed with Skaffold, with images
  loaded onto its nodes; `prod` runs on a remote Kubernetes cluster and pulls images from a
  registry (ghcr.io). The registry, image and pull credentials MUST be set only in values files or
  install-time flags, never in chart templates or application code."
- Sync Impact Report (HTML comment at the top): 1.3.0 → 1.4.0, modified I, II, V and Technology &
  Deployment Constraints, removed the IaC clauses, templates checked, no deferred items. It stays
  for review and is removed before the `docs(constitution)` commit (Governance), its content
  moving to the commit body (R10).

### Commits (R11)

1. `docs(constitution): amend to v1.4.0 (helm charts as the deployable unit)`
2. `chore(deploy): remove the pulumi program`
3. `docs(deploy): deploy with skaffold and helm`

Only task files staged; the workflow owns git.

## Complexity Tracking

| Violation | Why Needed | Simpler Alternative Rejected Because |
| :--- | :--- | :--- |
| Principle V (v1.3.0) mandates Pulumi stacks and forbids `helm install` as the deployment path | The feature's purpose is to make the Helm chart the deployable unit and remove Pulumi | Keeping the clause would block the feature; the spec's own amendment (FR-015, governance route) removes the conflict in the same change, before the other commits |
