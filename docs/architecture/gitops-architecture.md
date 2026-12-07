# GitOps Architecture

## 1. Overview

This document describes the GitOps deployment architecture for the Spring Boot Java homepage application running on Amazon Elastic Kubernetes Service (Amazon EKS).

The project separates application build and image publishing from Kubernetes deployment configuration:

- Source repository contains Java application code and GitHub Actions CI/CD workflow.
- Amazon ECR stores application container images.
- GitOps repository contains Kubernetes manifests and Kustomize configuration.
- Argo CD monitors the GitOps repository and reconciles the desired state in Amazon EKS.

## 2. Repositories and AWS Resources

| Component | Configuration | Responsibility |
|---|---|---|
| Source repository | Daniyal1Hazari/eks-cicd-java-app | Java application and CI/CD |
| GitOps repository | Daniyal1Hazari/eks-cicd-java-gitops | Kubernetes manifests |
| AWS Region | ap-south-1 | AWS resources |
| EKS cluster | eks-project-cluster | Runs Kubernetes workloads |
| ECR repository | eks-cicd-java-app | Stores Docker images |
| Argo CD namespace | argocd | Runs Argo CD |
| Application namespace | default | Runs Java application |
| Argo CD Application | java-homepage | Tracks and syncs GitOps configuration |

## 3. End-to-End CI/CD and GitOps Flow

1. Developer pushes application changes to the main branch.
2. GitHub Actions checks out the source code and validates required files.
3. Maven builds and tests the Java application.
4. On pushes to main, GitHub Actions obtains temporary AWS credentials through GitHub OIDC.
5. The workflow builds the Docker image and pushes it to Amazon ECR, tagged with the Git commit SHA.
6. GitHub Actions checks out the GitOps repository and updates the image tag in `kubernetes/kustomization.yaml`.
7. The updated configuration is committed and pushed to the GitOps repository.
8. Argo CD detects the Git change and synchronizes the desired state to EKS.
9. Kubernetes performs the Deployment rollout and maintains the configured replica count.

Pull requests run source validation and Java build/test jobs. Image publishing and GitOps updates run on pushes, not pull requests.

## 4. Kubernetes Deployment Design

The Kubernetes configuration is stored in the `kubernetes/` directory.

| Manifest | Responsibility |
|---|---|
| `deployment.yaml` | Defines two Java application replicas, container image, environment variables, ports and resource limits |
| `service.yaml` | Exposes the application internally through a ClusterIP Service |
| `ingress.yaml` | Defines an internet-facing AWS Application Load Balancer |
| `kustomization.yaml` | Groups manifests and defines the image tag updated by GitHub Actions |

The Java application listens on container port 8080. The Kubernetes Service exposes port 80 and forwards traffic to port 8080.

The Ingress routes HTTP traffic from the Application Load Balancer to the Kubernetes Service.

## 5. Argo CD Reconciliation

Argo CD runs in the `argocd` namespace and manages the `java-homepage` application.

Configuration:

- Repository: `https://github.com/Daniyal1Hazari/eks-cicd-java-gitops`
- Target branch: `main`
- Manifest path: `kubernetes`

Automated synchronization, pruning and self-healing are enabled.

Argo CD applies the desired configuration from Git. GitHub Actions does not directly deploy the application using `kubectl`.

## 6. Architecture Diagram

```text
Developer
   |
   | Push application code to main
   v
GitHub Source Repository
(eks-cicd-java-app)
   |
   v
GitHub Actions
   |
   +--> Source validation
   |
   +--> Maven build and tests
   |
   +--> GitHub OIDC authentication
   |
   v
Docker Image Build
   |
   v
Amazon ECR
   |
   | Image tagged with Git commit SHA
   v
GitHub Actions updates
GitOps repository
(kubernetes/kustomization.yaml)
   |
   v
GitOps Repository
(eks-cicd-java-gitops)
   |
   | Argo CD watches kubernetes/
   v
Argo CD
   |
   | Automated synchronization
   v
Amazon EKS
   |
   v
Kubernetes Deployment
(2 Java application replicas)
   |
   v
ClusterIP Service
   |
   v
AWS Application Load Balancer
   |
   v
End User (HTTP)
```

## 7. Deployment and Access Notes

- EKS worker nodes are deployed in private subnets.
- The application is exposed through an internet-facing Application Load Balancer.
- The Kubernetes Service uses ClusterIP and is not directly internet-facing.
- The current Ingress listener is HTTP on port 80. HTTPS is not configured in this manifest.
- Each application pod requests 100m CPU and 256Mi memory.
- Each application pod has limits of 500m CPU and 512Mi memory.

## 8. Source of Truth

The GitOps repository is the source of truth for Kubernetes application configuration.

Changes to the desired deployment state should be made through reviewed Git commits to this repository.

Application source code and CI/CD workflow remain in the source repository. AWS infrastructure configuration is managed separately from these Kubernetes application manifests.
