# AETHER - Cloud-Native AI Platform

AETHER is a Kubernetes-oriented architecture for an AI inference platform using Ollama, Redis, Prometheus, and Grafana.

> **Status:** Submitted to the Meshery Catalog; awaiting maintainer review. Catalog publication is not yet confirmed.

## Architecture overview

![AETHER Meshery architecture overview](screenshots/aether-overview.png.png)

The Meshery design currently contains **19 components** and **32 relationships**.

- **AI inference:** Ollama Deployment and Service
- **Supporting data service:** Redis Deployment and Service
- **Observability:** Prometheus and Grafana Deployments and Services
- **Kubernetes configuration:** Namespace, ConfigMap, Secret, PersistentVolumeClaim, Ingress, HorizontalPodAutoscaler, and NetworkPolicy
- **Design format:** Meshery `designs.meshery.io/v1beta3`

## Repository structure

```text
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
```

## Files

- [`architecture/AETHER.yml`](architecture/AETHER.yml): Meshery Kanvas design export.
- [`docs/architecture.md`](docs/architecture.md): component overview and design intent.
- [`docs/deployment-notes.md`](docs/deployment-notes.md): environment prerequisites and items to verify before deployment.
- [`PROGRESS.md`](PROGRESS.md): project progress and current Catalog review status.

## Validation

The design was reported as passing Meshery validation with zero validation errors after correcting the Redis `--appendonly` argument to the string `yes`.

Schema validation does **not** prove that workloads will deploy or operate successfully on a Kubernetes cluster. Review the deployment notes before using this architecture.

## Security

Do not commit real credentials, tokens, kubeconfig files, or private cluster details. The Grafana Secret in the design is a placeholder and must be replaced with an environment-specific secret before deployment.

## License

No license has been selected yet. Until a license is added, default copyright applies and reuse permissions are not automatically granted.
