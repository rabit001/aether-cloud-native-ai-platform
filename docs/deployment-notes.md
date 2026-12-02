# Deployment Notes and Caveats

This repository documents an architecture design, not a verified production deployment. Before deploying into any cluster, review and configure the following.

## Prerequisites and checks

1. **Storage:** Ensure the target cluster has a suitable StorageClass and provisioner for the Ollama model-cache PersistentVolumeClaim.
2. **Autoscaling:** Install and verify `metrics-server`; confirm the HPA target and resource metrics are appropriate for the cluster.
3. **Ollama model:** Pull and configure the required model before expecting inference requests to succeed.
4. **Grafana credentials:** The design's Grafana Secret is a placeholder. Replace it with a strong, environment-specific credential. Do not commit real secrets to this repository.
5. **Prometheus scraping:** Verify the configured scrape targets and metrics endpoints. Do not assume an endpoint is available without testing the deployed Ollama version and configuration.
6. **NetworkPolicy:** Confirm the cluster CNI enforces NetworkPolicy and review allowed ingress/egress paths, including DNS and required service traffic.
7. **Ingress:** Configure an Ingress controller, hostname, TLS, and any required authentication for the target environment.
8. **Resources:** Set and validate CPU/memory requests and limits based on measured workload needs.
9. **Redis:** Review persistence, authentication, resource sizing, and network exposure before production use.
10. **Operational readiness:** Add health checks, logging, backups, alerting, and recovery procedures appropriate to the deployment.

## Validation status

Meshery schema validation was reported as passing with zero errors after changing Redis `--appendonly` from a boolean to the string `yes`.

This is not equivalent to Kubernetes API server validation, a successful rollout, or end-to-end runtime testing. Those checks must be performed separately in a suitable test cluster.
