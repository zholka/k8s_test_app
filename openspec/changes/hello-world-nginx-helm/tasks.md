# Tasks

## 1. Minimal Nginx Container Image

- [ ] 1.1 Create static `index.html` with "Hello World" content and `Dockerfile` based on `nginx:alpine-slim` (plus `.dockerignore`) and verify `docker build` succeeds cleanly.
- [ ] 1.2 Run the built container locally on port `80` and verify `curl -s http://localhost/` returns HTTP `200` with "Hello World".

## 2. GitHub Actions CI/CD Pipeline

- [x] 2.1 Add `.github/workflows/docker-publish.yml` to build on pull requests to `main` and build + push `ghcr.io/zholka/k8s_test_app` (`latest` and commit SHA tags) on pushes to `main` using `GITHUB_TOKEN`, and verify the workflow YAML is valid.

## 3. k3s Helm Chart (HTTP + Private GHCR + Traefik Ingress)

- [x] 3.1 Create Helm chart under `charts/k8s-test-app/` (`Chart.yaml`, `values.yaml`, `templates/_helpers.tpl`, `templates/deployment.yaml`, `templates/service.yaml`, `templates/ingress.yaml`, `templates/NOTES.txt`) configured for `ghcr.io/zholka/k8s_test_app`, `imagePullSecrets`, `ClusterIP` port `80`, and catch-all `traefik` `Ingress`.
- [x] 3.2 Run `helm lint charts/k8s-test-app` and `helm template charts/k8s-test-app` (both with default catch-all values and with `imagePullSecrets` + `ingress.hosts` overrides) and verify all rendered manifests are valid.
- [x] 3.3 Document k3s `docker-registry` secret creation and `helm upgrade --install` commands in `README.md` and verify the documented commands match the chart values.
