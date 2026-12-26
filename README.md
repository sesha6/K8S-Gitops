# Kubernetes GitOps Deployment Automation | Helm + Argo CD

## 📌 Project Overview

This project demonstrates an automated Kubernetes deployment workflow using **GitOps principles, Helm Charts and Argo CD**.

Instead of manually deploying applications to Kubernetes, the desired application state is maintained in a Git repository. Argo CD continuously monitors the repository and automatically synchronizes changes with the Kubernetes cluster.

Helm provides reusable and configurable Kubernetes manifests, while Argo CD handles continuous deployment and reconciliation.

### 🎯 Objectives

- Implement GitOps-based Kubernetes deployment automation.
- Manage application deployments using reusable Helm Charts.
- Automate synchronization between Git and Kubernetes using Argo CD.
- Implement Kubernetes Deployments, Services and Namespaces.
- Configure health probes and resource controls.
- Maintain Git as the single source of truth for application configuration.

---

## 🏗️ Architecture & Deployment Flow

```text
       Developer
           |
           | Code / Configuration Changes
           v
      GitHub Repository
           |
           v
        Argo CD
           |
           | Monitors Git Repository
           |
           v
     Detects Configuration Changes
           |
           v
      Helm Chart Rendering
           |
           v
    Kubernetes API Server
           |
           v
    Kubernetes Deployment
           |
           v
      Application Pods
           |
           v
      Kubernetes Service
           |
           v
    Application Access
```

**GitOps Reconciliation:**

Argo CD continuously compares the desired state defined in Git with the actual state running inside Kubernetes.

If configuration changes are detected, Argo CD synchronizes the cluster to match the desired state, according to its configured synchronization policy.

---

## 📂 Repository Structure

```text
K8S-Gitops/
│
├── argocd/
│   └── application.yaml
│
├── helm/
│   └── app/
│       ├── templates/
│       │   ├── deployment.yaml
│       │   └── service.yaml
│       │
│       ├── Chart.yaml
│       └── values.yaml
│
├── k8s/
│   ├── namespace.yaml
│   ├── app-deployment.yaml
│   └── app-service.yaml
│
└── README.md
```

### File Responsibilities

| File | Purpose |
|---|---|
| `argocd/application.yaml` | Defines the Argo CD application and Git repository configuration. |
| `helm/app/Chart.yaml` | Contains Helm chart metadata and version information. |
| `helm/app/values.yaml` | Maintains configurable deployment values. |
| `helm/app/templates/deployment.yaml` | Defines the Kubernetes Deployment template. |
| `helm/app/templates/service.yaml` | Defines the Kubernetes Service template. |
| `k8s/namespace.yaml` | Creates an isolated Kubernetes namespace. |
| `k8s/app-deployment.yaml` | Standalone Kubernetes Deployment manifest. |
| `k8s/app-service.yaml` | Standalone Kubernetes Service manifest. |

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Kubernetes | Container orchestration |
| Helm | Kubernetes package and configuration management |
| Argo CD | GitOps-based continuous deployment |
| Git | Version control and desired-state management |
| GitHub | Central configuration repository |
| YAML | Kubernetes and deployment configuration |

---

## ⚙️ Prerequisites

Install or configure the following before starting:

- A running Kubernetes cluster (Minikube, Kind, EKS or another supported cluster).
- `kubectl` CLI.
- Helm 3.
- Argo CD installed in the Kubernetes cluster.
- Git.
- Access to this GitHub repository.

Verify installations:

```bash
kubectl version --client
helm version
argocd version --client
git --version
```

Verify Kubernetes connectivity:

```bash
kubectl get nodes
kubectl cluster-info
```

---

## 🚀 Implementation & Setup

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>

cd K8S-Gitops
```

### Step 2: Configure Kubernetes Namespace

Create the namespace using the provided manifest:

```bash
kubectl apply -f k8s/namespace.yaml
```

Verify:

```bash
kubectl get namespaces
```

### Step 3: Validate the Helm Chart

Navigate to the repository root:

```bash
helm lint ./helm/app
```

Render Kubernetes manifests locally:

```bash
helm template devsecops-app ./helm/app \
  --namespace devsecops
```

This validates the Helm chart rendering before deployment.

### Step 4: Configure Argo CD

Ensure Argo CD is installed and accessible.

For a local cluster, expose the Argo CD server:

```bash
kubectl port-forward svc/argocd-server \
  -n argocd 8080:443
```

Access the Argo CD UI:

```text
https://localhost:8080
```

Log in using your configured Argo CD credentials.

### Step 5: Configure the Argo CD Application

Update `argocd/application.yaml` with your GitHub repository URL and verify these settings:

- Repository URL: Your GitHub repository.
- Target revision: `main`.
- Path: `helm/app`.
- Destination cluster: Kubernetes cluster.
- Destination namespace: `devsecops`.

Apply the Argo CD application:

```bash
kubectl apply -f argocd/application.yaml
```

Verify:

```bash
kubectl get applications -n argocd
```

### Step 6: Synchronize the Application

Open the Argo CD UI and locate your application.

Check:

- Git repository connection.
- Helm chart configuration.
- Desired Kubernetes resources.
- Application synchronization status.
- Health status.

If automatic synchronization is not configured, synchronize manually:

```bash
argocd app sync <APPLICATION_NAME>
```

Check application status:

```bash
argocd app get <APPLICATION_NAME>
```

---

## 🔍 Verification & Monitoring

After successful synchronization, verify the Kubernetes resources.

**Check namespace:**

```bash
kubectl get namespaces
```

**Check deployments:**

```bash
kubectl get deployments -n devsecops
```

**Check pods:**

```bash
kubectl get pods -n devsecops
```

**Check services:**

```bash
kubectl get svc -n devsecops
```

**Check detailed pod information:**

```bash
kubectl describe pods -n devsecops
```

**Check application logs:**

```bash
kubectl logs -l app=<YOUR_APP_LABEL> -n devsecops
```

### Expected Argo CD Status

| Parameter | Expected Status |
|---|---|
| Sync Status | Synced |
| Health Status | Healthy |
| Deployment | Available |
| Pods | Running |
| Service | Created |

*Actual resource names and readiness depend on your Helm values and Kubernetes configuration.*

---

## 🔄 GitOps Change Management

One of the key advantages of this project is automated deployment through Git.

Example workflow:

1. Developer modifies `helm/app/values.yaml`.
2. Developer commits and pushes changes to GitHub.
3. Argo CD detects the repository changes.
4. Argo CD renders the updated Helm chart.
5. Kubernetes receives the updated desired configuration.
6. Kubernetes reconciles the resources.
7. Argo CD reports the latest synchronization and health status.

Example:

```bash
git add helm/app/values.yaml

git commit -m "Update application deployment configuration"

git push origin main
```

If automated synchronization is enabled, Argo CD applies the changes automatically. Otherwise, trigger a manual synchronization.

---

## 🧪 Helm Deployment Testing (Optional)

The Helm chart can also be tested independently of Argo CD.

Install:

```bash
helm install devsecops-app ./helm/app \
  --namespace devsecops \
  --create-namespace
```

Upgrade:

```bash
helm upgrade devsecops-app ./helm/app \
  --namespace devsecops
```

Check releases:

```bash
helm list -n devsecops
```

Rollback:

```bash
helm history devsecops-app -n devsecops

helm rollback devsecops-app 1 -n devsecops
```

**Important:** Use either the Argo CD-managed Helm deployment or standalone Helm deployment for a given release. Avoid independently managing the same Kubernetes resources through both methods.

---

## 🛠️ Troubleshooting

| Problem | Possible Cause | Troubleshooting |
|---|---|---|
| Argo CD OutOfSync | Git and cluster configurations differ | Check Git changes and synchronize |
| Argo CD OutOfSync persists | Incorrect repository path or target revision | Verify `application.yaml` |
| Application Degraded | Pods failing readiness or health checks | Check pod events and logs |
| ImagePullBackOff | Incorrect image or registry credentials | Verify image and pull secrets |
| CrashLoopBackOff | Application startup failure | Inspect container logs |
| Helm rendering failure | Invalid YAML or template values | Run `helm lint` and `helm template` |
| Application not accessible | Service or networking configuration issue | Check Service endpoints and port configuration |

Useful commands:

```bash
kubectl get events -n devsecops --sort-by=.metadata.creationTimestamp

kubectl describe deployment -n devsecops

kubectl get endpoints -n devsecops

argocd app get <APPLICATION_NAME>
```

---

## 🧹 Cleanup

Delete the Argo CD application:

```bash
kubectl delete -f argocd/application.yaml
```

If you deployed standalone Helm resources:

```bash
helm uninstall devsecops-app -n devsecops
```

Delete the namespace after confirming that no required workloads remain:

```bash
kubectl delete namespace devsecops
```

---

## 💡 Real-World DevOps Use Case

Consider an organization running multiple microservices on Amazon EKS.

Developers frequently update application configurations, container image versions and resource limits.

Instead of manually connecting to Kubernetes and applying YAML files, the organization maintains deployment configurations in Git.

Argo CD continuously monitors the repository and synchronizes approved changes with the EKS cluster.

Helm provides reusable deployment templates across environments such as Development, Staging and Production.

This approach improves:

- Deployment consistency.
- Configuration version control.
- Deployment traceability.
- Operational visibility.
- Recovery through Git history and deployment rollback strategies.

---

## 🎯 Key Interview Concepts Demonstrated

1. What is GitOps and how does it differ from traditional CI/CD?
2. What is the role of Argo CD in Kubernetes?
3. How does Argo CD detect configuration changes?
4. What is the difference between Sync Status and Health Status?
5. What is Helm and why do we use Helm Charts?
6. What is the purpose of `Chart.yaml` and `values.yaml`?
7. What happens when someone manually modifies a Kubernetes resource?
8. What is the difference between Helm rollback and Git-based rollback?
9. How do you manage application deployments across multiple environments?
10. How do you troubleshoot an OutOfSync or Degraded application?

---

## 👨‍💻 Author

**DevOps Engineering Portfolio Project**

Built to demonstrate practical knowledge of Kubernetes, Helm, GitOps workflows and Argo CD-based deployment automation.

**Focus Areas:** Kubernetes | Helm | Argo CD | GitOps | YAML | Continuous Deployment

---

⭐ If you find this project useful, feel free to explore, fork and improve it.
