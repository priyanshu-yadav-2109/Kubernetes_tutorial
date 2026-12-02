# Kubernetes Tutorial & MLOps Practice

A hands-on repository for learning and practicing **Kubernetes (K8s)** container orchestration locally using **Docker Desktop** and **Minikube** on Windows.

---

## 🛠️ Tech Stack & Tools

- **Containerization:** Docker Desktop
- **Local Kubernetes Cluster:** Minikube (`--driver=docker`)
- **CLI Tool:** `kubectl`
- **OS / Environment:** Windows 11 (PowerShell) & VS Code

---

## 📁 Project Structure

```text
Kubernetes_tutorial/
├── Dockerfile             # Container image definition for the test application
├── deployement.yaml       # Kubernetes Deployment & Service manifests
└── README.md              # Project documentation and setup guide
```

---

## 🚀 Getting Started

### 1. Prerequisites
Ensure the following tools are installed and available in your system `PATH`:
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (running in the background)
- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)

### 2. Start the Local Cluster
Open PowerShell, verify Docker Desktop is running, and start Minikube:

```powershell
minikube start --driver=docker
minikube status
kubectl get nodes
```

### 3. Build & Load the Docker Image into Minikube
Build your local Docker image and load it directly into Minikube's container runtime so Kubernetes can pull it locally without pushing to Docker Hub:

```powershell
docker build -t kubernetes-test-app:latest .
minikube image load kubernetes-test-app:latest
```

### 4. Deploy to Kubernetes
Apply the Kubernetes manifest file to create the Deployment and Pods:

```powershell
kubectl apply -f deployement.yaml
```

### 5. Verify Pods & Services
Check the status of your running pods, deployments, and services:

```powershell
kubectl get pods
kubectl get deployments
kubectl get services
```

To inspect logs or debug a specific pod:
```powershell
kubectl logs <pod-name>
kubectl describe pod <pod-name>
```

---

## 🧹 Cleanup

To remove the deployed resources or stop the Minikube cluster when finished:

```powershell
kubectl delete -f deployement.yaml
minikube stop
```

---

## 🐛 Common Troubleshooting

- **`connectex: No connection could be made because the target machine actively refused it`**
  - **Cause:** Docker Desktop was restarted or Minikube is currently stopped.
  - **Fix:** Ensure Docker Desktop is open and run `minikube start` to refresh the `kubectl` API server endpoint.

- **`ErrImagePull` or `ErrImageNeverPull`**
  - **Cause:** Minikube cannot find the local Docker image.
  - **Fix:** Run `minikube image load kubernetes-test-app:latest` and ensure `imagePullPolicy: IfNotPresent` (or `Never`) is set in your YAML manifest.
