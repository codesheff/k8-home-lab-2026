# Monitoring

This directory contains monitoring stack configurations.

## Components

- **Prometheus**: Metrics collection and storage
- **Grafana**: Metrics visualization and dashboards
- **AlertManager**: Alert routing and management
- **Exporters**: Various metric exporters

## Setup

```bash
kubectl apply -k monitoring/
```

## Access

- Grafana: http://grafana.local
- Prometheus: http://prometheus.local
- AlertManager: http://alertmanager.local

## Dashboards

Pre-configured dashboards for:
- Cluster overview
- Node metrics
- Pod metrics
- Application-specific metrics

## Alerts

Default alert rules for:
- High CPU/Memory usage
- Pod failures
- Node issues
