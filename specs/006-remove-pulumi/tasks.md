# Tasks: Remove Pulumi, Helm charts become the deployable unit

**Input**: Design documents from `specs/006-remove-pulumi/` (plan.md, spec.md, research.md, data-model.md, contracts/deploy-commands.md, quickstart.md)

**Prerequisites**: plan.md, spec.md

**Tests**: None requested. Validation is by the checks in quickstart.md (`git grep`, `mise run lint`, `mise run test`, `mise run docs`, `helm template`).

**Organization**: Grouped by user story. The repository paths below are relative to the worktree root. Commits follow plan R11 (constitution, removal, docs); the workflow owns git, tasks only edit files.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: User story (US1 to US4)

## Phase 1: Setup

**Purpose**: Confirm the starting point

- [X] T001 Confirm the baseline: run `git grep -il pulumi -- . ':!specs' ':!CHANGELOG.md'` and note the matching files against the plan's file list (expected: `pulumi/`, `.mise.toml`, `.github/workflows/images.yaml`, `.golangci.yaml`, `.github/renovate.json5`, `.github/SECURITY.md`, `.specify/memory/constitution.md`, `README.md`, `docs/metrik-*.md`); never read or copy the maintainer's local `pulumi/Pulumi.prod.yaml` edit

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: The constitution amendment resolves the Principle V conflict (Pulumi mandated) for every later change (FR-015, SC-007, first commit)

- [X] T002 Amend `.specify/memory/constitution.md` from 1.3.0 to 1.4.0 following `.claude/skills/speckit-constitution/SKILL.md`: Principle I (l.11) apps-only modules, II (l.33-34) values files or install-time flags, V (l.62-63) Helm chart under `deploy/chart` as the deployable unit, language (l.74) "for apps", packaging (l.80) ko images and Helm charts, environments (l.81-84) `dev` kind with Skaffold and `prod` remote cluster pulling from a registry with the registry/image/pull-credentials rule; no Pulumi, IaC, stack or operator wording; update the version line and Last Amended, write the Sync Impact Report comment, then remove it again before the commit (plan R10; its content goes to the commit body); verify with `grep -inE 'pulumi|iac|stack|operator' .specify/memory/constitution.md` returning nothing

**Checkpoint**: Constitution at 1.4.0

---

## Phase 3: User Story 1 - Deploy locally without Pulumi (Priority: P1) MVP

**Goal**: A contributor deploys on kind with Skaffold only, per the doc.

**Independent Test**: Follow only the local section of `docs/metrik-deployment.md` on a fresh `kind-dev` cluster: `skaffold run -p dev` installs both charts, `skaffold dev` runs the loop.

- [X] T003 [US1] Rewrite the intro and Prerequisites of `docs/metrik-deployment.md`: ko image plus Helm chart per app, `dev` (kind, Skaffold) and `prod` (remote, registry), "environment" instead of "stack", no Pulumi account, login or CLI in prerequisites (FR-006)
- [X] T004 [US1] Rewrite "Local deployment (dev on kind)" in `docs/metrik-deployment.md` per contracts/deploy-commands.md: `### 1. Create the cluster`, `### 2. Deploy` (`kubectx kind-dev`, `skaffold run -p dev`, why `-p dev` is explicit, namespaces `dev-demo-api`/`dev-metrik` created without pod-security labels, pods and logs check), `### 3. Inner loop` (`skaffold dev`, Ctrl+C removes it), merging the former "Inner loop with Skaffold" section (FR-007); leave `skaffold.yaml` untouched

**Checkpoint**: Local path documented

---

## Phase 4: User Story 2 - Deploy to a remote cluster with plain commands (Priority: P1)

**Goal**: Operator deploys both charts to a remote cluster with documented `kubectl` and `helm` commands.

**Independent Test**: Run the documented prod commands (or `helm template` and `kubectl --dry-run=client` renders): release and namespace `prod-demo-api` and `prod-metrik`, ConfigMap `prod-metrik` matches `apps/metrik/configs/prod-values.yaml`.

- [X] T005 [US2] Rewrite "Remote deployment (prod from a registry)" in `docs/metrik-deployment.md` (heading text kept so the architecture link resolves): keep `### 1. Get a read credential (private packages only)`; `### 2. Create the namespaces` for `prod-demo-api` and `prod-metrik` with `kubectl create namespace` and `kubectl label` for `pod-security.kubernetes.io/enforce=restricted` and `enforce-version=v1.35`, plus one sentence that `v1.35` is the pinned pod-security version and may be raised to the cluster's Kubernetes minor version, without naming Pulumi (FR-002, FR-008, R7)
- [X] T006 [US2] In the same section of `docs/metrik-deployment.md` write `### 3. Pull credentials` with `#### Pull-credential modes` table (a created, b existing, c none; heading text kept so `#pull-credential-modes` resolves); mode a uses `read -rs`, `printf` piped to `base64`, then `kubectl create secret generic registry-credentials --type=kubernetes.io/dockerconfigjson --from-file=.dockerconfigjson=/dev/stdin`, no token as an argument, `unset REGISTRY_TOKEN auth` afterwards (FR-009, R6); modes a and b reference `imagePullSecrets[0].name`
- [X] T007 [US2] In the same section of `docs/metrik-deployment.md` write `### 4. Install` with both `helm upgrade --install` blocks in full, demo-api first (`--namespace`, `--values apps/<app>/configs/prod-values.yaml`, `--set image.repository`, `--set image.tag`, `--wait --timeout 2m`), every bracketed `--set` single-quoted, digest pinning as `image.tag=<tag>@sha256:<digest>` with `crane digest`, and the former "Using the chart without Pulumi" content (custom values file, `helm upgrade` to change checks, live reload) merged in (FR-008, FR-010, FR-013)
- [X] T008 [US2] In `docs/metrik-deployment.md` add `### Setting rules` (repository without tag or digest; tag `X.Y.Z` or `sha-<7 hex>` optionally `@sha256:<64 hex>`; exactly one credential mode; nothing enforces them before install until the operator exists) and `### When it fails` (no pre-install validation, unpullable image fails `helm` after 2 minutes, `kubectl describe pod -n prod-metrik`) (FR-011)
- [X] T009 [US2] Update the remaining sections of `docs/metrik-deployment.md`: "Published images" and "Verify an image" (remote installs always set `image.tag`); "Other registries" with Docker Hub, Artifact Registry and ECR expressed as `image.repository`, server, user and token for the mode-a command per the contract's registry table (FR-012); "The Helm chart" example comment `<stack>-<release>` to `<env>-<release>` in the doc only; "Upgrading from the `api` names" with `<env>`, Pulumi bullet removed, `helm uninstall dev-api` kept; "Cleanup" as `helm uninstall` or `skaffold delete -p dev` plus `kind delete cluster --name dev` (FR-013)

**Checkpoint**: Remote path documented; `docs/metrik-deployment.md` has no Pulumi mention

---

## Phase 5: User Story 3 - Repository carries no Pulumi module or reference (Priority: P1)

**Goal**: The Pulumi module and its tooling references are gone; default lint and test cover two modules.

**Independent Test**: `git grep -il pulumi -- . ':!specs' ':!CHANGELOG.md'` returns nothing; `mise run lint` and `mise run test` iterate over `apps/demo-api` and `apps/metrik` only.

- [X] T010 [US3] Delete the `pulumi/` directory with `git rm -r pulumi`, then check `git status --short -- pulumi` shows deletions only and remove untracked leftovers with `command rm -rf pulumi` (FR-001)
- [X] T011 [P] [US3] Edit `.mise.toml`: drop the pulumi tool pin (l.13), set both module lists (l.24, l.36) to `apps/demo-api apps/metrik`, reword the test comment (l.38-39) as in plan "Removal"; add nothing new (FR-003)
- [X] T012 [P] [US3] Edit `.github/workflows/images.yaml` l.33 so `all='["apps/demo-api","apps/metrik"]'`; change nothing else (FR-004, FR-016)
- [X] T013 [P] [US3] Edit `.golangci.yaml` depguard allow list: drop `github.com/pulumi` and the three `pulumi/...` entries (FR-005)
- [X] T014 [P] [US3] Edit `.github/renovate.json5`: drop the "pulumi program go modules" rule (l.39-47) and both "pulumi" group rules (l.82-97), keep the "Groups across managers" comment on the `ci` rule; confirm the file still parses as JSON5 (FR-005)
- [X] T015 [P] [US3] Edit `.github/SECURITY.md` scope to "the metrik application, its Helm chart and the images ..." without the Pulumi program (FR-005)

**Checkpoint**: Run `mise run lint` and `mise run test`; both iterate over two modules and pass

---

## Phase 6: User Story 4 - Docs describe Helm and Skaffold (Priority: P2)

**Goal**: README, architecture, contributing and roadmap describe Helm charts and Skaffold.

**Independent Test**: Read each doc; `mise run docs` builds with no errors or broken anchors and the architecture diagram renders.

- [X] T016 [P] [US4] Edit `README.md` l.12 and the "Deployment included" bullet per plan "Other docs": Helm chart per app, ko images signed to ghcr.io, Skaffold loop for `dev`, documented Helm commands for `prod`; no operator mention (FR-014)
- [X] T017 [P] [US4] Edit `docs/metrik-architecture.md`: replace the `pulumi/` module table row with `apps/*/deploy/chart`; replace the `Stack` node of the Delivery diagram with `Skaffold["skaffold run / dev"] -->|dev| Release` and `Helm["helm upgrade --install"] -->|prod| Release`; relabel `NS` as "Namespace<br/>(prod: pod security restricted)"; rewrite the image-source paragraph (merge the Skaffold paragraph, keep the `#remote-deployment-prod-from-a-registry` link) (FR-014)
- [X] T018 [P] [US4] Edit `docs/metrik-contributing.md`: `MODULES=apps/metrik mise run lint   # only the listed modules` (FR-014)
- [X] T019 [P] [US4] Edit `docs/metrik-roadmap.md` Delivered line to "Helm charts, with an OpenAPI-described Demo API"; add no row, no operator (FR-014)

**Checkpoint**: All docs updated

---

## Phase 7: Polish and Cross-Cutting

**Purpose**: Validate against SC-001 to SC-007 using quickstart.md

- [X] T020 Run `git grep -il pulumi -- . ':!specs' ':!CHANGELOG.md'`; it must return nothing; reword any hit (FR-002, SC-001)
- [X] T021 Run `mise run lint` and `mise run test`; confirm the two-module iteration (SC-002) and that `skaffold.yaml`, `apps/**`, `specs/001*` to `specs/005*` and `CHANGELOG.md` are unchanged via `git status` (FR-016, FR-017)
- [X] T022 Run `helm template` for both charts with the documented prod flags and `kubectl create secret ... --dry-run=client -o yaml` for the mode-a command; confirm the ConfigMap name `prod-metrik` matches `apps/metrik/configs/prod-values.yaml` (SC-006)
- [X] T023 Run `mise run docs`; confirm zero errors and zero broken internal anchors (`#pull-credential-modes`, `#remote-deployment-prod-from-a-registry`, `#2-deploy`) and check the rendered Delivery diagram on the architecture page (SC-004)
- [ ] T024 Follow quickstart.md for the manual kind run (`skaffold run -p dev`, `skaffold dev`) and the image workflow check on the PR (SC-003, SC-005)

---

## Dependencies & Execution Order

- Setup (T001) first; Foundational (T002) next and is the first commit.
- US1 (T003, T004) and US2 (T005 to T009) edit the same file, `docs/metrik-deployment.md`: sequential, T003 to T009 in order. They form the third commit together with US4.
- US3 (T010 to T015) is independent of US1/US2 and is the second commit; T010 first, T011 to T015 parallel.
- US4 (T016 to T019) is parallel (distinct files); T017 links to anchors written in T005/T006/T004, so do it after US2.
- Polish (T020 to T024) after all stories.

### Parallel Opportunities

- T011, T012, T013, T014, T015 together after T010.
- T016, T017, T018, T019 together.
- The US3 chain can run in parallel with the doc chain T003 to T009.

## Implementation Strategy

### MVP First

1. T001, T002 (constitution unblocks the rest).
2. US3 (T010 to T015): the core point of the change, a repository without the Pulumi module; validate with T020 to T021.
3. US1 and US2 (the documentation replacing the removed deploy path), then US4, then Polish.

### Incremental Delivery

Commits per plan R11: (1) T002; (2) T010 to T015; (3) T003 to T009 and T016 to T019. Removal must not land without the doc rewrite on the same PR, since the doc is the replacement path.
