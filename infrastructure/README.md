# Infrastructure

This directory contains core infrastructure components for the Kubernetes cluster.

## Components

### Ingress
- Ingress controllers (NGINX, Traefik)
- TLS/SSL certificates
- External access configuration

### Monitoring
- Prometheus for metrics collection
- Grafana for visualization
- Alert Manager for alerting
- Custom dashboards and rules

### Logging
- Log aggregation (Loki, ELK stack)
- Log forwarding and retention
- Log analysis and querying

### Storage
- Persistent volume configurations
- Storage classes
- CSI drivers

## Deployment

Deploy all infrastructure components:

```bash
kubectl apply -k infrastructure/
```

Or deploy individual components:

```bash
kubectl apply -k infrastructure/ingress/
kubectl apply -k infrastructure/monitoring/
kubectl apply -k infrastructure/logging/
kubectl apply -k infrastructure/storage/
```

## Prerequisites

Some components may require:
- Specific Kubernetes versions
- Node labels or taints
- External dependencies
- Configuration secrets

Refer to individual component READMEs for details.
