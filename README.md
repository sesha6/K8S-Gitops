# Kubernetes GitOps Deployment Automation

Example GitOps repository layout for deploying an application with Helm and Argo CD.

## Flow
Developer change -> Git repository -> Argo CD detects desired-state change -> Kubernetes applies Helm chart -> health status is observed.

## Contents
- `k8s/namespace.yaml`: isolated namespace.
- `k8s/app-deployment.yaml`: Deployment with probes and resource controls.
- `k8s/app-service.yaml`: ClusterIP service.
- `helm/app/`: reusable Helm chart.
- `argocd/application.yaml`: Argo CD Application pointing to the chart.

## Use
Install a Kubernetes cluster and Argo CD separately, update the repository URL in `argocd/application.yaml`, then apply that Application manifest. Replace the sample image with an image you own. This repository is a reference implementation; it has not been deployed by this package generator.
