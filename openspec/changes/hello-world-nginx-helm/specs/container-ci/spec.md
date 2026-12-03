# Spec Delta

## Purpose

Defines the GitHub Actions CI/CD workflow that builds the container image and publishes it to GitHub Container Registry.

## ADDED Requirements

### Requirement: Build and push container image to GHCR
The CI pipeline SHALL build the container image from the repository `Dockerfile` and push it to `ghcr.io/zholka/k8s_test_app` when changes are pushed to `main`.

#### Scenario: Push to main publishes image
- **WHEN** a commit is pushed to the `main` branch
- **THEN** the workflow authenticates to `ghcr.io`, builds the image, and pushes it with `latest` and commit SHA tags

### Requirement: Validate container build on pull requests
The CI pipeline SHALL build the container image on pull requests targeting `main` without pushing to the registry.

#### Scenario: Pull request triggers build-only check
- **WHEN** a pull request is opened or updated against `main`
- **THEN** the workflow builds the container image to verify the `Dockerfile` and does not push to `ghcr.io`
