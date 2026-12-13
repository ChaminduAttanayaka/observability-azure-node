# Observability on Azure AKS Nodes

Public-ready Prometheus and Grafana deployment for **Microsoft Azure Kubernetes Service (AKS) node-based clusters**.

## Features

- Prometheus monitoring for AKS workloads and worker nodes
- Grafana dashboards and persistent storage
- Kubernetes node and cAdvisor metric scraping
- Node-level alerting suitable for AKS worker nodes
- Azure `managed-csi` persistent volumes
- Jenkins deployment using Azure CLI and AKS credentials
- Public Helm repositories only
- No embedded production credentials or private infrastructure identifiers

## Prerequisites

- Azure CLI
- `kubectl`
- Helm 3
- An existing AKS cluster
- Jenkins credentials named `azure-client-id`, `azure-client-secret`, `azure-tenant-id`, and `azure-subscription-id`
- A Jenkins username/password credential named `grafana-admin`. The pipeline creates the `grafana-credentials` Secret from it, so no password is ever committed

## Deploy manually

```bash
az login
az aks get-credentials --resource-group <RESOURCE_GROUP> --name <AKS_CLUSTER>

kubectl create namespace observability --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f manifests/grafana-secret.example.yaml

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update

helm upgrade --install grafana grafana/grafana \
  -n observability -f values/grafana-values.yaml

helm upgrade --install prometheus prometheus-community/prometheus \
  -n observability -f values/prometheus-values.yaml
```

> Replace the example Grafana password before deployment. For production, create the secret through your secret-management workflow rather than committing a real password.

## Storage

The included values use the AKS `managed-csi` storage class. Adjust this if your AKS environment uses a different Azure Disk CSI storage class.

## Release

Initial public release: `v1.0.0`.

## License

MIT
