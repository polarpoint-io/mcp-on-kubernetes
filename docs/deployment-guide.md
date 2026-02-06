# MCP Deployment Guide

This guide walks you through deploying MCP services using kind, ArgoCD, and External Secrets Operator.

## Setup Instructions

1. **Create Kubernetes cluster**:
   ```bash
   ./scripts/setup-kind.sh
   ```

2. **Deploy ArgoCD**:
   - Apply ArgoCD installation manifest (already in the script).

3. **Deploy MCP Application**:
   ```bash
   kubectl apply -f argo/argo-application.yaml
   ```

4. **Apply Additional Manifests**:
   Add your external secrets and service definitions to the `manifests/` folder.

## Best Practices
- Use RBAC to restrict access.
- Monitor deployments with ArgoCD.