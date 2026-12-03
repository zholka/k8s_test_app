# Spec Delta

## Purpose

Defines the minimalistic HTTP web server container image that serves a static "Hello World" page using nginx on port 80.

## ADDED Requirements

### Requirement: Serve static Hello World page over HTTP
The container image SHALL serve an HTTP `200 OK` response containing "Hello World" at the root path `/` on port `80`.

#### Scenario: Root HTTP request returns Hello World
- **WHEN** an HTTP `GET /` request is sent to port `80` of the running container
- **THEN** the server responds with status `200 OK` and a body containing `Hello World`

### Requirement: Minimalistic nginx container image
The container image MUST be built on `nginx:alpine-slim` and contain only the base nginx runtime and the static web content required to serve the page.

#### Scenario: Image uses alpine-slim base
- **WHEN** the container image is inspected or built from the `Dockerfile`
- **THEN** its base image is `nginx:alpine-slim` and it runs nginx in the foreground without extra application runtimes
