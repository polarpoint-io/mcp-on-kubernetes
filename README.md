# MCP on Kubernetes

This repository hosts resources and step-by-step instructions for deploying and managing **Model Context Protocol (MCP)** services on Kubernetes using:

- **kind**: Kubernetes in Docker
- **ArgoCD**: GitOps continuous delivery tool.
- **External Secrets Operator**: Secure secrets management.
- **Hive Project**: Framework for MCP hosting.

## Features

- Scripts and manifests for local Kubernetes testing with **kind**.
- GitOps-driven deployment workflows using **ArgoCD**.
- External secret management for sensitive configuration.
- Integration with **Hive Project** for MCP services.

## Repository Structure

- `manifests/`: Kubernetes YAML files for MCP services, ArgoCD Applications, and External Secrets Operator.
- `argo/`: Definitions for managing your GitOps workflows.
- `scripts/`: Helper scripts to set up your local environment.
- `docs/`: Documentation files for detailed setup.

## Prerequisites

- Docker (required for kind).
- A GitHub account for repository integration.
- Access to the Polarpoint-io organization.

Stay tuned for the first tutorial on deploying MCPs with these tools! We'll cover:

1. Setting up a Kubernetes cluster with kind.
2. Deploying ArgoCD for GitOps workflows.
3. Managing secrets using External Secrets Operator.
4. Building and running MCP services with the Hive Project.