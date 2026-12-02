<div align="center">

# AETHER
### Cloud-Native AI Platform Architecture

A Kubernetes-oriented reference architecture for AI inference, supporting services, and observability, modeled in Meshery Kanvas.

[![Meshery](https://img.shields.io/badge/Designed%20with-Meshery-00B39F?logo=meshery&logoColor=white)](https://meshery.io/)
[![Kubernetes](https://img.shields.io/badge/Platform-Kubernetes-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Ollama](https://img.shields.io/badge/AI-Ollama-black)](https://ollama.com/)
[![Redis](https://img.shields.io/badge/Data-Redis-DC382D?logo=redis&logoColor=white)](https://redis.io/)
[![Prometheus](https://img.shields.io/badge/Monitoring-Prometheus-E6522C?logo=prometheus&logoColor=white)](https://prometheus.io/)
[![Grafana](https://img.shields.io/badge/Dashboards-Grafana-F46800?logo=grafana&logoColor=white)](https://grafana.com/)

</div>

> **Meshery Catalog:** Published. The AETHER design was approved by Meshery maintainers and is available in the public Catalog.

[**View AETHER in the Meshery Catalog**](https://cloud.meshery.io/catalog/content/catalog/aether-933ead3b-8991-4274-bf96-4f12191f03d3)

## Architecture overview

![AETHER Meshery architecture overview](screenshots/aether-overview.png.png)

AETHER's Meshery design contains **19 components** and **32 relationships**.

| Layer | Components | Purpose |
|---|---|---|
| AI inference | Ollama Deployment and Service | Hosts the model-inference service |
| Supporting data | Redis Deployment and Service | Provides a supporting in-memory data service |
| Observability | Prometheus and Grafana Deployments and Services | Represents metrics collection and dashboards |
| Persistence | Ollama model-cache PersistentVolumeClaim | Models persistent storage for model data |
| Traffic and scaling | Grafana Ingress and Ollama HorizontalPodAutoscaler | Represents ingress and autoscaling configuration |
| Cluster configuration | Namespace, ConfigMap, Secret, NetworkPolicy | Groups and configures platform resources |

## Technology stack

- **Architecture modeling:** Meshery Kanvas
- **Container orchestration target:** Kubernetes
- **Inference runtime:** Ollama
- **Supporting data service:** Redis
- **Metrics and dashboards:** Prometheus and Grafana

## Repository contents

~~~text
.
├── README.md
├── PROGRESS.md
├── architecture/
│   ├── AETHER.yml
│   └── README.md
├── docs/
│   ├── architecture.md
│   └── deployment-notes.md
└── screenshots/
    └── aether-overview.png.png
~~~

| Path | Description |
|---|---|
| [architecture/AETHER.yml](architecture/AETHER.yml) | Meshery Kanvas design export |
| [docs/architecture.md](docs/architecture.md) | Component inventory and architecture intent |
| [docs/deployment-notes.md](docs/deployment-notes.md) | Prerequisites and deployment checks |
| [PROGRESS.md](PROGRESS.md) | Work completed and current project status |
| [screenshots/](screenshots/) | Architecture evidence |

## Validation and scope

The design was reported as passing Meshery validation with **zero validation errors** after the Redis --appendonly argument was corrected to the string "yes".

**Important:** This repository currently documents an architecture design. Meshery schema validation and Catalog publication are not proof of Kubernetes deployment, successful rollouts, live inference, service connectivity, or functioning monitoring. Those require separate testing in a target cluster.

Before deployment, review [Deployment Notes](docs/deployment-notes.md), including storage provisioning, metrics-server, model availability, credentials, Prometheus scrape targets, NetworkPolicy enforcement, ingress configuration, and resource sizing.

## Security

- Never commit real passwords, tokens, kubeconfig files, or private cluster details.
- The Grafana Secret represented in the design is a placeholder. Replace it with an environment-specific secret before deployment.
- Review network exposure and authentication before using any service outside a trusted test environment.

## Meshery Catalog publication

The AETHER design was approved for publication by Meshery maintainers. Other users can now view and clone the design and collaborate on it in Kanvas.

**[Open the published AETHER Catalog entry](https://cloud.meshery.io/catalog/content/catalog/aether-933ead3b-8991-4274-bf96-4f12191f03d3)**

## License

No license has been selected yet. Until a license is added, default copyright applies and reuse permissions are not automatically granted.
