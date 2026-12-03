# k8s_test_app

Minimal `nginx:alpine-slim` web server listening on HTTP port `80` and serving a static `Hello World` page, built via GitHub Actions to GHCR and deployed to k3s with Helm.

## Local Container Test

```bash
docker build -t k8s-test-app .
docker run --rm -p 80:80 k8s-test-app
curl -s http://localhost/
```

## Deploy to k3s with Helm (HTTP Only)

1. Create a `docker-registry` secret in your target namespace so k3s can pull from the private `ghcr.io/zholka/k8s_test_app` package (use a GitHub Personal Access Token with `read:packages`):

```bash
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=<github-username> \
  --docker-password=<github-pat-with-read-packages>
```

2. Install or upgrade the Helm chart (uses Traefik catch-all HTTP Ingress on `/` by default):

```bash
helm upgrade --install k8s-test-app ./charts/k8s-test-app \
  --set 'imagePullSecrets[0].name=ghcr-secret'
```

3. Verify over HTTP:

```bash
curl -s http://<k3s-node-ip>/
```

To restrict Ingress to a specific hostname instead of catch-all:

```bash
helm upgrade --install k8s-test-app ./charts/k8s-test-app \
  --set 'imagePullSecrets[0].name=ghcr-secret' \
  --set 'ingress.hosts[0].host=hello.local' \
  --set 'ingress.hosts[0].paths[0].path=/' \
  --set 'ingress.hosts[0].paths[0].pathType=Prefix'
```
