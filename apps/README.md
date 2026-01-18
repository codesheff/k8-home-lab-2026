# Applications

This directory contains application deployments organized by environment.

## Structure

- `development/` - Applications for the development environment
- `production/` - Applications for the production environment
- `staging/` - Applications for the staging environment

## Deployment

Each environment directory contains Kubernetes manifests and/or Kustomize overlays for deploying applications.

### Development

```bash
kubectl apply -k apps/development/
```

### Staging

```bash
kubectl apply -k apps/staging/
```

### Production

```bash
kubectl apply -k apps/production/
```

## Adding New Applications

1. Create a new directory for your application
2. Add Kubernetes manifests (deployment, service, configmap, etc.)
3. Consider using Kustomize for environment-specific configurations
4. Document any prerequisites or dependencies
