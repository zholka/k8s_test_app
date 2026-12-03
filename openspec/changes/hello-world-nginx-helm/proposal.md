# Proposal

## Why

The repository currently has only a placeholder [README.md](file:///home/zholka/k8s_test_app/README.md) and no runnable application, container image, CI/CD pipeline, or Kubernetes manifests. We need a minimal, reproducible baseline to build and deploy a simple HTTP "Hello World" nginx web server onto a k3s cluster via Helm.

## What Changes

- Add a minimal static "Hello World" HTML page and `Dockerfile` based on `nginx:alpine-slim` listening on HTTP port `80`.
- Add a GitHub Actions workflow to build and push the container image to GitHub Container Registry (`ghcr.io/zholka/k8s_test_app`) as a private package.
- Add a Helm chart targeting k3s (HTTP only) with:
  - A `Deployment` configured with `imagePullSecrets` for private GHCR pulls.
  - A `ClusterIP` `Service` exposing port `80`.
  - A Traefik `Ingress` (`ingressClassName: traefik`) configured with a catch-all HTTP `/` route by default and configurable `hosts` in `values.yaml`.

## Capabilities

### New Capabilities
- `hello-world-web`: Minimal `nginx:alpine-slim` container image serving a static "Hello World" HTTP page on port `80`.
- `container-ci`: GitHub Actions pipeline that builds and pushes versioned container images to `ghcr.io/zholka/k8s_test_app`.
- `k3s-helm-deployment`: Helm chart for deploying the HTTP web server to k3s with private registry `imagePullSecrets`, `ClusterIP` service, and catch-all Traefik `Ingress`.

### Modified Capabilities
<!-- None: greenfield project with no existing specs. -->

## Impact

- New application/container files (`Dockerfile`, static HTML page).
- New GitHub Actions workflow under `.github/workflows/`.
- New Helm chart directory (e.g., `charts/k8s-test-app/` or `chart/`).
- Requires a Kubernetes `docker-registry` Secret in the target k3s namespace for pulling from private GHCR.
