# Contract: documented deployment commands

The deployment doc (`docs/metrik-deployment.md`) is the interface this feature exposes. This
contract fixes the command shapes it must contain; wording around them is free. All commands run
from the repository root, in zsh or bash.

## Local (dev on kind)

```shell
kind create cluster --name dev --image kindest/node:v1.37.0 --wait 5m
kubectx kind-dev
skaffold run -p dev     # deploy once; -p dev is required: the profile auto-activates only on `skaffold dev`
skaffold dev            # inner loop; Ctrl+C removes what it deployed
```

## Remote (prod from a registry), per chart

Run for `demo-api` first, then `metrik` (Metrik's prod checks call the Demo API). `<app>` is
`demo-api` or `metrik`; the release and namespace are both `prod-<app>`.

1. Namespace with the restricted pod-security level:

   ```shell
   kubectl create namespace prod-<app>
   kubectl label namespace prod-<app> \
     pod-security.kubernetes.io/enforce=restricted \
     pod-security.kubernetes.io/enforce-version=v1.35
   ```

   One sentence beside it: `v1.35` is the pinned pod-security version, which may be raised to the
   cluster's Kubernetes minor version.

2. Pull credentials, one mode for both charts:

   - mode a (created), once per namespace. The token is read without echo (or from a key file
     with `REGISTRY_TOKEN=$(<key.json)`) and reaches `kubectl` only through stdin: `printf` is a
     shell builtin, so the token is in no process argument and no history entry:

     ```shell
     read -rs REGISTRY_TOKEN
     auth=$(printf '%s:%s' '<user>' "${REGISTRY_TOKEN}" | base64 | tr -d '\n')
     printf '{"auths":{"%s":{"auth":"%s"}}}' '<server>' "${auth}" |
       kubectl create secret generic registry-credentials --namespace prod-<app> \
         --type=kubernetes.io/dockerconfigjson --from-file=.dockerconfigjson=/dev/stdin
     unset REGISTRY_TOKEN auth
     ```

     then add `--set 'imagePullSecrets[0].name=registry-credentials'` to step 3;
   - mode b (existing): add `--set 'imagePullSecrets[0].name=<existing secret>'` to step 3;
   - mode c (none): add nothing.

3. Install or upgrade:

   ```shell
   helm upgrade --install prod-<app> apps/<app>/deploy/chart/<app> \
     --namespace prod-<app> \
     --values apps/<app>/configs/prod-values.yaml \
     --set image.repository=ghcr.io/pdemagny/<app> \
     --set image.tag=<X.Y.Z | sha-<7 hex>>[@sha256:<64 hex>] \
     --wait --timeout 2m
   ```

   The doc writes both charts out in full (no `<app>` placeholder in the copy-paste blocks); the
   digest comes from `crane digest ghcr.io/pdemagny/<app>:<tag>`.

## Cleanup

```shell
helm uninstall prod-metrik -n prod-metrik
helm uninstall prod-demo-api -n prod-demo-api
skaffold delete -p dev        # or Ctrl+C after `skaffold dev`
kind delete cluster --name dev
```

Deleting the prod namespaces (`kubectl delete namespace …`) is optional and also removes the pull
secrets.

## Registry-specific values (mode a inputs)

| Registry | `image.repository` | `<server>` | `<user>` | Token |
| :--- | :--- | :--- | :--- | :--- |
| ghcr.io (private) | `ghcr.io/<owner>/<app>` | `ghcr.io` | GitHub user | classic PAT, `read:packages` only |
| Docker Hub | `docker.io/<user>/<app>` | `https://index.docker.io/v1/` | Docker Hub user | read-only access token |
| Artifact Registry | `<region>-docker.pkg.dev/<project>/<repository>/<app>` | `<region>-docker.pkg.dev` | `_json_key` | service-account JSON key (prefer mode c on GKE) |
| Amazon ECR | `<account>.dkr.ecr.<region>.amazonaws.com/<app>` | `<account>.dkr.ecr.<region>.amazonaws.com` | `AWS` | `aws ecr get-login-password`, expires after 12 h (prefer mode c on EKS) |
