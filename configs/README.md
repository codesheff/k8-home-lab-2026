# Configuration Templates and Examples

This directory contains configuration templates and examples for the K8s home lab.

## Structure

- `examples/` - Example configurations for common scenarios

## Purpose

These templates serve as:
- Starting points for your own configurations
- Reference implementations
- Best practice examples
- Documentation

## Usage

1. Copy the example configuration you need
2. Customize values for your environment
3. Apply to your cluster

```bash
cp configs/examples/example-app.yaml apps/development/my-app.yaml
# Edit my-app.yaml with your values
kubectl apply -f apps/development/my-app.yaml
```

## Configuration Management

Consider using:
- **Kustomize**: For managing variations across environments
- **Helm**: For templating complex applications
- **ConfigMaps/Secrets**: For environment-specific values

## Security Note

⚠️ Never commit sensitive information like:
- Passwords
- API keys
- Private keys
- Certificates

Use Kubernetes Secrets or external secret management tools instead.
