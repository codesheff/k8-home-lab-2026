# K8s Home Lab 2026

A comprehensive Kubernetes home lab setup for learning, testing, and experimentation with cloud-native technologies.

## 📋 Table of Contents

- [Overview](#overview)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Components](#components)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This repository contains the configuration and manifests for a Kubernetes home lab environment. It's designed to provide hands-on experience with:

- Kubernetes cluster management
- GitOps workflows
- Infrastructure as Code (IaC)
- Cloud-native application deployment
- Monitoring and observability
- Security and networking

## 🛠 Prerequisites

Before you begin, ensure you have the following installed:

- **Kubernetes Cluster**: Kind, K3s, Minikube, or a full K8s installation
- **kubectl**: Kubernetes command-line tool (v1.28+)
- **Helm**: Package manager for Kubernetes (v3.0+)
- **Git**: Version control system

Optional but recommended:
- Docker or Podman
- kustomize
- kubectx/kubens
- k9s (terminal UI for Kubernetes)

## 📁 Project Structure

```
.
├── apps/                    # Application deployments
│   ├── development/        # Development environment apps
│   ├── production/         # Production environment apps
│   └── staging/            # Staging environment apps
├── infrastructure/          # Core infrastructure components
│   ├── ingress/            # Ingress controllers
│   ├── monitoring/         # Monitoring stack (Prometheus, Grafana)
│   ├── logging/            # Logging stack (Loki, ELK)
│   └── storage/            # Storage solutions
├── docs/                    # Documentation
│   ├── setup/              # Setup guides
│   ├── architecture/       # Architecture decisions
│   └── troubleshooting/    # Common issues and solutions
├── scripts/                 # Automation scripts
│   ├── setup/              # Setup automation
│   └── maintenance/        # Maintenance scripts
└── configs/                 # Configuration templates
    └── examples/           # Example configurations
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/codesheff/k8-home-lab-2026.git
cd k8-home-lab-2026
```

### 2. Set Up Your Kubernetes Cluster

Choose your preferred Kubernetes distribution and follow the setup guide in [docs/setup/](./docs/setup/).

### 3. Deploy Core Infrastructure

```bash
# Apply core infrastructure components
kubectl apply -k infrastructure/
```

### 4. Deploy Applications

```bash
# Deploy applications to your chosen environment
kubectl apply -k apps/development/
```

## 🧩 Components

### Infrastructure

- **Ingress Controller**: NGINX or Traefik for external access
- **Monitoring**: Prometheus & Grafana for metrics and visualization
- **Logging**: Centralized logging solution
- **Storage**: Persistent storage solutions

### Applications

- Sample applications for testing and learning
- Microservices examples
- Database deployments
- CI/CD pipelines

## 📚 Documentation

Detailed documentation is available in the [docs/](./docs/) directory:

- [Setup Guide](./docs/setup/README.md)
- [Architecture Overview](./docs/architecture/README.md)
- [Troubleshooting](./docs/troubleshooting/README.md)

## 🤝 Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).