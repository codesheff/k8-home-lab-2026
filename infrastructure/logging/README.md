# Logging

This directory contains logging infrastructure configurations.

## Components

Choose one of:
- **Loki + Promtail**: Lightweight log aggregation
- **ELK Stack**: Elasticsearch, Logstash, Kibana
- **Fluentd/Fluent-bit**: Log forwarding and processing

## Setup

```bash
kubectl apply -k logging/
```

## Log Collection

- Container logs
- Application logs
- System logs
- Audit logs

## Retention

Configure log retention policies based on:
- Storage capacity
- Compliance requirements
- Query performance

## Querying

Access logs through:
- Grafana (with Loki)
- Kibana (with ELK)
- Command-line tools
