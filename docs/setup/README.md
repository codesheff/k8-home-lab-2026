# Setup Guides

Step-by-step instructions for setting up your K8s home lab.

## Quick Start

1. [Prerequisites](./prerequisites.md) - Software and hardware requirements
2. [Cluster Setup](./cluster-setup.md) - Installing and configuring Kubernetes
3. [Infrastructure Deployment](./infrastructure-deployment.md) - Deploying core components
4. [First Application](./first-application.md) - Deploying your first app

## Kubernetes Distributions

Choose the distribution that fits your needs:

### Kind (Kubernetes in Docker)
- Best for: Quick testing and development
- Resources: Minimal (runs in Docker)
- Setup time: Minutes
- [Kind Setup Guide](./kind-setup.md)

### K3s (Lightweight Kubernetes)
- Best for: Resource-constrained environments
- Resources: Low (as little as 512MB RAM)
- Setup time: Minutes
- [K3s Setup Guide](./k3s-setup.md)

### Minikube
- Best for: Local development and testing
- Resources: Moderate
- Setup time: Minutes
- [Minikube Setup Guide](./minikube-setup.md)

### Full Kubernetes (kubeadm)
- Best for: Production-like environments
- Resources: Higher (multiple nodes recommended)
- Setup time: Hours
- [Kubeadm Setup Guide](./kubeadm-setup.md)

## Next Steps

After cluster setup:
1. Deploy infrastructure components
2. Configure kubectl and contexts
3. Set up monitoring and logging
4. Deploy sample applications
5. Configure ingress and networking
