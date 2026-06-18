# 🎬 Netflix Clone Deployment on Kubernetes (AWS EKS)

[![AWS](https://img.shields.io/badge/AWS-EKS%20%7C%20ECR%20%7C%20ALB-orange?logo=amazonaws)](https://aws.amazon.com)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Deployments%20%7C%20Ingress%20%7C%20HPA-blue?logo=kubernetes)](https://kubernetes.io)
[![Docker](https://img.shields.io/badge/Docker-Containerized-blue?logo=docker)](https://docker.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📌 Project Overview

Production-grade deployment of a **containerized Netflix clone application** on **Amazon EKS** — demonstrating real-world Kubernetes orchestration on AWS managed infrastructure. Covers the full container lifecycle: Dockerize → push to ECR → deploy to EKS → expose via Ingress → autoscale with HPA.

---

## 🏗️ Architecture

```
User Request (HTTPS)
        │
        ▼
AWS Load Balancer (ALB)
        │
        ▼
Kubernetes Ingress (AWS Load Balancer Controller)
        │
        ▼
Kubernetes Service (ClusterIP)
        │
        ▼
Netflix Clone Pods (Deployment — 3 replicas)
        │
        ├── Horizontal Pod Autoscaler (HPA)
        │     └── Scales 2–10 replicas based on CPU
        │
        └── Amazon ECR (container image registry)
```

---

## ⚙️ AWS & Kubernetes Components

| Component | Technology |
|---|---|
| Kubernetes Cluster | Amazon EKS (managed control plane) |
| Container Registry | Amazon ECR |
| Container Runtime | Docker |
| External Traffic | AWS Load Balancer Controller + Ingress |
| Autoscaling | Horizontal Pod Autoscaler (HPA) |
| Node Group | EC2 managed node group |
| IAM | IRSA (IAM Roles for Service Accounts) |
| Monitoring | CloudWatch Container Insights |

---

## 🔑 Key Features

- ✅ **Full Docker pipeline** — Dockerfile → build → tag → push to ECR → pull in EKS
- ✅ **Rolling update strategy** — zero-downtime deployments; old pods replaced gradually
- ✅ **HPA** — auto-scales from 2 to 10 replicas based on CPU utilization (target: 60%)
- ✅ **Liveness & readiness probes** — Kubernetes restarts unhealthy pods automatically
- ✅ **Resource limits** — CPU and memory requests/limits set on every container
- ✅ **HTTPS termination** — ALB handles SSL, pods serve HTTP internally
- ✅ **IRSA** — pods access AWS services (ECR, CloudWatch) without hardcoded credentials

---

## 📁 Repository Structure

```
netflix-clone-eks/
├── Dockerfile                    # Multi-stage Docker build
├── k8s/
│   ├── deployment.yaml           # 3 replicas, rolling update, probes, limits
│   ├── service.yaml              # ClusterIP service
│   ├── ingress.yaml              # ALB Ingress with HTTPS
│   └── hpa.yaml                  # Horizontal Pod Autoscaler
├── ecr/
│   └── push.sh                   # Build, tag, and push image to ECR
├── eks/
│   └── cluster-config.yaml       # eksctl cluster definition
└── README.md
```

---

## 🚀 How to Deploy

### Prerequisites
- AWS CLI configured
- `kubectl` installed
- `eksctl` installed
- Docker Desktop running

```bash
# 1. Create EKS cluster
eksctl create cluster -f eks/cluster-config.yaml

# 2. Build and push Docker image to ECR
bash ecr/push.sh

# 3. Install AWS Load Balancer Controller
helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=netflix-clone-cluster \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller

# 4. Deploy application
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/ingress.yaml
kubectl apply -f k8s/hpa.yaml

# 5. Get the ALB DNS name
kubectl get ingress netflix-ingress
```

---

## 📊 Kubernetes Deployment Spec Highlights

```yaml
# Deployment strategy — zero downtime
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1
    maxSurge: 1

# Health probes
livenessProbe:
  httpGet:
    path: /health
    port: 3000
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 3000
  initialDelaySeconds: 10
  periodSeconds: 5

# Resource limits
resources:
  requests:
    cpu: "250m"
    memory: "256Mi"
  limits:
    cpu: "500m"
    memory: "512Mi"
```

---

## 🛠️ Technologies

`Amazon EKS` `Amazon ECR` `Docker` `Kubernetes` `Deployments` `Services` `Ingress` `HPA` `AWS Load Balancer Controller` `IAM` `IRSA` `CloudWatch Container Insights`

---

## 👤 Author

**Vaibhav Kanyal**  
[LinkedIn](https://linkedin.com/in/vaibhavkanyal) · [GitHub](https://github.com/vaibh1213)  
AWS Solutions Architect Associate (Exam: July 2026)
