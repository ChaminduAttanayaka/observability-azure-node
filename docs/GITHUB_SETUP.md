# GitHub Repository Setup

Recommended repository name: `observability-azure-node`

Repository description:

> Prometheus and Grafana observability stack for Azure AKS worker nodes with Helm, Jenkins, persistent storage, and reusable alerting rules.

Recommended topics:

`azure`, `aks`, `kubernetes`, `prometheus`, `grafana`, `helm`, `jenkins`, `observability`, `monitoring`, `devops`

## First push

```bash
git init
git branch -M main
git add .
git commit -m "Initial public release v1.0.0"
git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/observability-azure-node.git
git push -u origin main

git tag -a v1.0.0 -m "v1.0.0 - Initial public release"
git push origin v1.0.0
```
