# Design

## Context

See [proposal.md](file:///home/zholka/k8s_test_app/openspec/changes/hello-world-nginx-helm/proposal.md) for motivation. The repository is greenfield (`zholka/k8s_test_app`) and targets a k3s cluster using its bundled Traefik Ingress controller, pulling images from a private GitHub Container Registry (`ghcr.io/zholka/k8s_test_app`) over HTTP only.

## Goals / Non-Goals

**Goals:**
- Minimalistic container image (`nginx:alpine-slim`) with a single static `index.html` served on port `80`.
- Automated GitHub Actions CI/CD workflow pushing `latest` and commit-SHA tags to `ghcr.io/zholka/k8s_test_app`.
- Clean, k3s-ready Helm chart (`charts/k8s-test-app/`) with `Deployment` (`imagePullSecrets`), `ClusterIP` `Service`, and catch-all Traefik `Ingress`.

**Non-Goals:**
- TLS/HTTPS termination, cert-manager, or Let's Encrypt configuration (HTTP only for now).
- Automated CD / GitOps deployment from GitHub Actions into the k3s cluster.
- Custom nginx routing, dynamic backends, or multi-container pods.

## Decisions

1. **Base image: `nginx:alpine-slim` on port `80`**
   - *Rationale:* Smallest official nginx image (~12–15 MB compressed) that listens on port `80` out of the box without custom `nginx.conf` changes.
   - *Alternatives considered:* `nginxinc/nginx-unprivileged:alpine-slim` (requires port `8080` inside the container, rejected for now for simplicity), scratch/distroless custom static build (higher maintenance).

2. **GitHub Actions with `GITHUB_TOKEN` and `docker/build-push-action`**
   - *Rationale:* Native GHCR authentication via `packages: write` permission requires no extra repository secrets. Tagging with both `latest` and `sha-<short>` supports quick iteration and pinned rollbacks.
   - *Alternatives considered:* Manual `docker build` + `k3s ctr images import` (does not scale or automate via CI).

3. **Helm chart layout (`charts/k8s-test-app/`) with Traefik catch-all Ingress**
   - *Rationale:* Placing the chart under `charts/k8s-test-app/` keeps the repo root clean. Defaulting `ingress.className: traefik` and omitting `host` on the default `/` rule allows immediate HTTP access via `http://<k3s-node-ip>/` without DNS or `/etc/hosts` changes, while `ingress.hosts` remains configurable in `values.yaml`.
   - *Alternatives considered:* `NodePort` or `LoadBalancer` Service (bypasses Ingress; Traefik Ingress is the standard HTTP entry point on k3s).

4. **Private GHCR pull via `imagePullSecrets` in `values.yaml`**
   - *Rationale:* Since the GHCR package is private, the Helm chart accepts `imagePullSecrets` (e.g., `[{ name: ghcr-secret }]`) and documents creating the `docker-registry` Secret in the target namespace rather than embedding credentials in the chart.

## Risks / Trade-offs

- **Catch-all Ingress conflict** → On a shared k3s cluster with other Ingresses that also omit `host`, Traefik routing could collide. Mitigation: `ingress.hosts` is exposed in `values.yaml` so a specific hostname can be set at install time (`--set ingress.hosts[0].host=...`).
- **Missing `imagePullSecrets` at deploy time** → Pods will fail with `ImagePullBackOff` if the secret is not created in the target namespace. Mitigation: Document the `kubectl create secret docker-registry` command in `README.md` / chart `NOTES.txt`.
- **`nginx:alpine-slim` runs master process as root** → Acceptable for this test app; if strict non-root Pod Security Standards are enabled later, switching to `nginxinc/nginx-unprivileged:alpine-slim` on port `8080` is straightforward.
