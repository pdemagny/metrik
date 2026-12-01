# Feature Specification: Remove Pulumi, Helm charts become the deployable unit

**Feature Branch**: `remove-pulumi`

**Created**: 2026-12-01

**Status**: Draft

**Input**: User description: "Remove Pulumi from metrik; Helm charts become the deployable unit (issue #25). Brief: specs/briefs/remove-pulumi.md"

## Overview

Metrik's deployment future is its Helm charts, and later a dedicated Kubernetes operator (out of scope here). The Pulumi program is an extra layer the maintainer no longer wants to carry: a third module to lint, test, update and keep in sync with the charts, and a Pulumi Cloud account that every reader of the docs needs before deploying. This feature removes the Pulumi program and every reference to it, rewrites the deployment documentation around Skaffold (local) and plain Helm plus documented `kubectl` steps (remote), and amends the project constitution to make the Helm chart the deployable unit. Images, charts and their values do not change.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Deploy locally without Pulumi (Priority: P1)

A contributor follows the deployment doc to run metrik on a local kind cluster. They create the cluster, then use Skaffold to build both images and install both charts. They need no Pulumi CLI and no Pulumi Cloud account.

**Why this priority**: It is the everyday path for every contributor and already works without Pulumi; the doc must say so and nothing else may block it.

**Independent Test**: On a fresh kind cluster with context `kind-dev`, follow only the local section of the deployment doc: both charts install, and the inner loop runs.

**Acceptance Scenarios**:

1. **Given** a kind cluster `kind-dev` and no Pulumi tooling, **When** the contributor runs the documented one-shot deploy command, **Then** both charts are installed.
2. **Given** the same cluster, **When** the contributor runs the documented inner-loop command, **Then** changes are rebuilt and redeployed.
3. **Given** the doc's prerequisites list, **When** read, **Then** it names no Pulumi account, login or CLI.

---

### User Story 2 - Deploy to a remote cluster with plain commands (Priority: P1)

An operator deploys both charts to a remote cluster, pulling images from a registry, using only documented `kubectl` and `helm` commands. The doc covers namespace creation with the restricted pod-security label, the three pull-credential modes, and the install command with image repository and tag (optionally pinned by digest). Release and namespace names are `prod-demo-api` and `prod-metrik`, matching what the prod values file expects.

**Why this priority**: This replaces the only remote deployment path; without it the removal leaves a documentation gap.

**Independent Test**: Copy-paste the documented prod commands for each chart against a remote (or test) cluster: namespaces are labelled, the release is installed, and the `prod-metrik` ConfigMap name matches the prod values file.

**Acceptance Scenarios**:

1. **Given** a remote cluster, **When** the operator runs the documented namespace commands, **Then** each namespace exists with the restricted pod-security level enforced.
2. **Given** private images, **When** the operator picks a documented credential mode (create a registry pull secret, reference an existing one, or none for public images or node identity), **Then** the install command uses the chart's pull-secret value consistently with that mode.
3. **Given** an image tag and digest, **When** the operator pins by digest, **Then** the doc gives the `tag@sha256:digest` form that the chart accepts.
4. **Given** the setting rules Pulumi used to validate, **When** the operator reads the doc, **Then** the rules are listed along with a statement that nothing enforces them before install until the operator exists.
5. **Given** credential mode (a), **When** the operator runs the documented secret commands, **Then** the registry token never appears on a command line (neither in shell history nor in the process list) and the shell variables holding it are unset afterwards.

---

### User Story 3 - Repository carries no Pulumi module or reference (Priority: P1)

A maintainer lints, tests and builds with the Pulumi program gone: the directory, its module in CI and tool tasks, its tool pin, its lint and dependency-update configuration, and its mention in the security policy are all removed. Default lint and test runs cover only the two app modules.

**Why this priority**: This is the point of the change: stop carrying the third module.

**Independent Test**: Search the tree (excluding historical specs and the changelog) for the word "pulumi" and get nothing; run default lint and test and see only the two app modules.

**Acceptance Scenarios**:

1. **Given** the change is applied, **When** the tracked files are searched case-insensitively for "pulumi" excluding `specs/` and `CHANGELOG.md` (`git grep -il pulumi -- . ':!specs' ':!CHANGELOG.md'`), **Then** there are no matches.
2. **Given** no module override, **When** lint and test run, **Then** they iterate over `apps/demo-api` and `apps/metrik` only and pass.
3. **Given** the image workflow, **When** it detects changes, **Then** its module list is `apps/demo-api` and `apps/metrik` only and the workflow passes on the PR.

---

### User Story 4 - Docs and constitution describe Helm and Skaffold (Priority: P2)

A reader of the README, architecture, contributing and roadmap docs sees Helm charts (and Skaffold for dev), not Pulumi. The constitution is amended (MINOR, 1.3.0 to 1.4.0) so that each deployable app ships a Helm chart as its deployable unit and registry, image and pull credentials are set only in values files or install-time flags.

**Why this priority**: Consistency and governance; depends on the removal but does not block it.

**Independent Test**: Read each named doc and the constitution; build the docs site and view the architecture page.

**Acceptance Scenarios**:

1. **Given** the architecture doc, **When** the module table, deploy diagram and image-source paragraph are read, **Then** they describe charts and Skaffold, and the diagram renders on the built page.
2. **Given** the contributing doc, **When** its `MODULES=` example is read, **Then** it uses an existing module.
3. **Given** the roadmap, **When** the Delivered line is read, **Then** it does not claim a Pulumi deployment and no new row is added.
4. **Given** the constitution, **When** read, **Then** it is at version 1.4.0 with an updated sync-impact report, mentions no Pulumi, IaC or stacks, and states the Helm-chart and values/flags rules.
5. **Given** the docs site build, **When** run, **Then** it completes without errors and without broken internal anchors to removed sections.

---

### Edge Cases

- The maintainer's uncommitted local edit to the prod stack file (real cluster context, encrypted password) is deleted with the directory and must never be committed or copied into the docs.
- The `dev` Skaffold profile only auto-activates on the inner-loop command with context `kind-dev`; the one-shot deploy command must name the profile explicitly, and the doc must say so.
- The chart has no digest value; digest pinning is documented through the tag value.
- Existing releases deployed through Pulumi are not covered by a migration section; the maintainer cleans up by hand.
- Mermaid diagram errors do not fail the docs build, so the rendered architecture page must be checked.
- Historical specs (001 to 005) and the changelog still mention Pulumi and stay untouched.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The Pulumi program directory MUST NOT exist in the repository.
- **FR-002**: No file outside `specs/` and `CHANGELOG.md` MUST mention Pulumi (case-insensitive).
- **FR-003**: The default lint and test tasks MUST cover only `apps/demo-api` and `apps/metrik`; the Pulumi CLI pin MUST be removed from the tool configuration, and nothing new is added to it.
- **FR-004**: The image workflow's change-detection module list MUST be exactly `apps/demo-api` and `apps/metrik`.
- **FR-005**: Lint configuration and dependency-update configuration MUST drop their Pulumi entries and groups; `.github/SECURITY.md` MUST drop the Pulumi program from its scope.
- **FR-006**: The deployment doc MUST list no Pulumi Cloud account, login or CLI among prerequisites.
- **FR-007**: The deployment doc's local section MUST document creating the kind cluster, a one-shot Skaffold deploy with the `dev` profile named explicitly, and the Skaffold inner loop, explaining why the profile is explicit; `skaffold.yaml` MUST NOT change.
- **FR-008**: The deployment doc's remote section MUST give, per chart, copy-pasteable commands using release and namespace names `prod-demo-api` and `prod-metrik`, covering in order: namespace creation and labelling with the restricted pod-security level (enforce and enforce-version); pull credentials; and `helm upgrade --install` with the prod values file, image repository, image tag, `--wait` and a 2-minute timeout.
- **FR-009**: The doc MUST keep the three pull-credential modes: (a) create a `registry-credentials` pull secret of type `kubernetes.io/dockerconfigjson` then reference it via `imagePullSecrets[0].name`, (b) reference an existing secret the same way, (c) none for public images or node identity. In mode (a) the token MUST be read without echo and reach `kubectl` through stdin, never as a command-line argument, so it appears in neither shell history nor process arguments; the doc MUST unset the variables holding it afterwards.
- **FR-010**: The doc MUST document digest pinning as `image.tag=<tag>@sha256:<digest>`.
- **FR-011**: The doc MUST list the setting rules previously validated (repository without tag or digest; tag `X.Y.Z` or `sha-<7 hex>`, optionally `@sha256:<64 hex>`; exactly one credential mode) and state that nothing enforces them before install until the operator exists.
- **FR-012**: The registry-specific sections (Docker Hub, Artifact Registry, ECR) MUST keep their content, expressed as values, flags and the `kubectl` secret command rather than stack keys.
- **FR-013**: "Using the chart without Pulumi" MUST be merged into the remote section; the Pulumi bullet of the `api`-rename upgrade notes and the Pulumi part of cleanup MUST be removed; cleanup MUST be `helm uninstall` or `skaffold delete`, plus `kind delete cluster`.
- **FR-014**: The README, architecture doc (module table, deploy diagram, image-source paragraph), contributing doc (`MODULES=` example uses an existing module) and roadmap Delivered line MUST describe Helm charts (and Skaffold for dev) without Pulumi; no roadmap row is added and the operator is not mentioned.
- **FR-015**: The constitution MUST be amended to version 1.4.0 via the constitution workflow, with an updated sync-impact report, covering all Pulumi, IaC and stack wording: each deployable app MUST ship a Helm chart under `deploy/chart`, the chart being the deployable unit; registry, image and pull credentials are set only in values files or install-time flags, never in application code or chart templates; IaC clauses dropped, "for apps and IaC" becomes "for apps"; `dev` and `prod` described without "stack" (kind with Skaffold; a remote cluster pulling from a registry). It MUST NOT name the operator.
- **FR-016**: Charts, values files, images and image workflow behaviour MUST remain unchanged; the change is not breaking for consumers.
- **FR-017**: Historical specs `001` to `005` and `CHANGELOG.md` MUST remain untouched.

### Key Entities

- **Deployable unit**: a Helm chart under an app's `deploy/chart`, configured only through values files or install-time flags.
- **Environment**: `dev` (kind with Skaffold) or `prod` (remote cluster pulling from a registry); no longer a "stack".
- **Pull credential mode**: created secret, existing secret, or none.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: A case-insensitive search for "pulumi" over tracked files, excluding `specs/` and `CHANGELOG.md` (`git grep -il pulumi -- . ':!specs' ':!CHANGELOG.md'`), returns zero matches.
- **SC-002**: Default lint and test runs pass and iterate over exactly two modules.
- **SC-003**: The image workflow passes on the PR with a two-module change-detection list.
- **SC-004**: The docs site builds with zero errors and zero broken internal anchors, and the architecture deploy diagram renders on the built page.
- **SC-005**: A new reader can deploy locally on kind using only the deployment doc, with no account or tool beyond those already required by the project.
- **SC-006**: The documented prod commands run as written against a remote cluster and produce releases `prod-demo-api` and `prod-metrik`, whose ConfigMap name matches the prod values file.
- **SC-007**: The constitution reads 1.4.0, contains zero mentions of Pulumi, IaC or stacks, and states both new rules.

## Assumptions

- Only the maintainer deploys through Pulumi today; no migration guidance is needed (brief, Out of scope).
- Pre-deploy config validation and enforced pod-security namespaces become manual documented steps; this gap is accepted until the operator exists.
- Constitution changes follow the constitution workflow with a MINOR bump since principles are rewritten, not removed.
- No new dependency or tool is introduced.

## Out of Scope

- The Kubernetes operator and any mention of it in the constitution or roadmap.
- Moving namespace and pod-security, pull-secret creation or config validation into the charts.
- A "Moving off Pulumi" migration section.
- Changes to charts, values files, `skaffold.yaml` or image workflow behaviour.
- Historical specs and the changelog.
