# Spec Delta

## Purpose

Defines the Helm chart for deploying the nginx Hello World web server on k3s over HTTP with private GHCR authentication and Traefik Ingress routing.

## ADDED Requirements

### Requirement: Private GHCR image pull configuration
The Helm chart Deployment SHALL support `imagePullSecrets` configured via `values.yaml` so k3s can pull from the private `ghcr.io/zholka/k8s_test_app` package.

#### Scenario: imagePullSecrets rendered when configured
- **WHEN** `imagePullSecrets` contains one or more secret names in `values.yaml`
- **THEN** the rendered `Deployment` includes `spec.template.spec.imagePullSecrets` with those secret references

### Requirement: ClusterIP Service on HTTP port 80
The Helm chart SHALL deploy a `ClusterIP` `Service` exposing port `80` targeting the nginx container port `80`.

#### Scenario: Service routes port 80 to pod
- **WHEN** the Helm chart is rendered with default values
- **THEN** a `Service` of type `ClusterIP` is created listening on port `80` and forwarding to container port `80`

### Requirement: Catch-all Traefik HTTP Ingress
The Helm chart SHALL deploy an `Ingress` resource using `ingressClassName: traefik` that routes all HTTP `/` traffic to the `ClusterIP` `Service` without requiring a hostname by default, while allowing optional `hosts` configuration.

#### Scenario: Default catch-all HTTP routing
- **WHEN** the Helm chart is rendered with default `ingress` values
- **THEN** an `Ingress` is created with `ingressClassName: traefik` and a rule with path `/` (`Prefix`) and no `host` restriction forwarding to the Service on port `80`

#### Scenario: Host-based HTTP routing override
- **WHEN** `ingress.hosts` is populated with a hostname in `values.yaml`
- **THEN** the rendered `Ingress` restricts routing to the specified hostnames
