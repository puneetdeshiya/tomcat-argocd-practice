# 🚀 Tomcat Deployment using Kubernetes & Argo CD

This project demonstrates how to deploy a containerized **Tomcat application** on a Kubernetes cluster using **Argo CD (GitOps approach)**. The Docker image is pulled directly from Docker Hub.

---

## 📦 Tech Stack

- Kubernetes (Kind Cluster / Any K8s cluster)
- Argo CD (GitOps Continuous Deployment)
- Docker Hub (Image Registry)
- Tomcat 9 (Java Application Server)

---

## 📁 Project Structure
├── deployment.yaml
├── service.yaml
└── README.md


---

## 🐳 Docker Image

The application uses a pre-built Docker image:

```

puneetdeshiya1/tomcat:latest

