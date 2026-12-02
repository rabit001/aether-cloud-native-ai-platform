# Architecture Overview

## Purpose

AETHER is a modular Kubernetes architecture intended as a foundation for AI inference workloads and supporting observability services.

## Components represented in the Meshery design

| Area | Components |
|---|---|
| Platform namespace | `aether-ai` |
| Configuration | `aether-prometheus-config`, `aether-grafana-admin` |
| Persistent storage | `ollama-model-cache` PersistentVolumeClaim |
| AI inference | `ollama-inference` Deployment, `ollama-service` Service |
| Supporting data service | `redis` Deployment, `redis-service` Service |
| Monitoring | `prometheus` Deployment, `prometheus-service` Service |
| Dashboards | `grafana` Deployment, `grafana-service` Service |
| Traffic and scaling | `aether-grafana-ingress`, `ollama-inference-hpa` |
| Network security | `aether-ai-default-deny` NetworkPolicy |

The Meshery export also includes four Container model components associated with workload definitions. The complete source of truth is the YAML design file.

## Design inventory

- Meshery design ID: `27ddf1ba-c0a9-4ae8-98f4-10558b3d04f2`
- Schema: `designs.meshery.io/v1beta3`
- Design version in export: `0.0.8`
- Components: 19
- Relationships: 32

## Important distinction

The component and relationship inventory describes the design model. It does not by itself demonstrate successful cluster deployment, live service connectivity, model inference, or monitoring data collection.
