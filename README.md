# AWS EKS Java Application – GitOps

Kubernetes GitOps repository for automated deployment of a Java Spring Boot application to Amazon EKS using Argo CD.

## Objectives

- Deploy a Java 21 Spring Boot application on Amazon EKS.
- Automate application builds and Docker image publishing using GitHub Actions.
- Store container images in private Amazon ECR.
- Implement GitOps-based continuous delivery using Argo CD.
- Automate Kubernetes deployments through Git repository changes.
- Manage application versions and rollbacks through Git.
- Expose the application using AWS Application Load Balancer.

## Architecture

```text
Developer
   |
   | Push application code
   v
GitHub Source Repository
   |
   v
GitHub Actions CI/CD
   |
   | Build, Test and Docker Image
   v
Amazon ECR
   |
   | Update image tag
   v
GitOps Repository
   |
   v
Argo CD
   |
   | Automated Sync
   v
Amazon EKS
   |
   v
Kubernetes Deployment
   |
   v
AWS Application Load Balancer
   |
   v
Java Homepage
```

## Main Components

| Component | Configuration |
|---|---|
| AWS Region | `ap-south-1` |
| EKS Cluster | `eks-project-cluster` |
| Node Group | `eks-project-nodegroup` |
| Container Registry | Amazon ECR |
| Application | Java Spring Boot |
| Java Version | 21 |
| CI/CD | GitHub Actions |
| GitOps | Argo CD 3.6.4 |
| Kubernetes Configuration | Kustomize |
| Deployment Replicas | 2 |
| Ingress | AWS ALB |

## Repository Structure

```text
eks-cicd-java-gitops/
│
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   └── kustomization.yaml
│
├── docs/
│   ├── architecture/
│   │   └── gitops-architecture.md
│   │
│   ├── aws-iam/
│   │   ├── eks-cluster-iam-policy.json
│   │   ├── eks-nodegroup-iam-policy.json
│   │   └── github-actions-ecr-access-policy.json
│   │
│   └── deployment/
│       ├── deployment-guide.md
│       └── troubleshooting.md
│
├── screenshots/
│   ├── README.md
│   └── [Project screenshots]
│
├── .gitignore
└── README.md
```

## Repositories

- **Source Repository:** [eks-cicd-java-app](https://github.com/Daniyal1Hazari/eks-cicd-java-app)
- **GitOps Repository:** [eks-cicd-java-gitops](https://github.com/Daniyal1Hazari/eks-cicd-java-gitops)

## GitOps Deployment

Argo CD monitors the GitOps repository and automatically synchronizes Kubernetes configuration changes with the Amazon EKS cluster.

| Configuration | Value |
|---|---|
| Argo CD Application | `java-homepage` |
| Namespace | `argocd` |
| Manifest Path | `kubernetes` |
| Automated Sync | Enabled |
| Prune | Enabled |
| Self-Heal | Enabled |

Kustomize manages Kubernetes resources and the application image tag through `kubernetes/kustomization.yaml`.

## Kubernetes Resources

| Resource | Name | Purpose |
|---|---|---|
| Deployment | `java-homepage` | Runs the Java application with two replicas |
| Service | `java-homepage-service` | Exposes the application inside the cluster |
| Ingress | AWS ALB Ingress | Provides external HTTP access |
| Kustomization | `kustomization.yaml` | Manages Kubernetes resources and image versions |

## Documentation

- [GitOps Architecture](docs/architecture/gitops-architecture.md)
- [AWS IAM Documentation](docs/aws-iam/)
- [Deployment Guide](docs/deployment/deployment-guide.md)
- [Troubleshooting Guide](docs/deployment/troubleshooting.md)
- [Kubernetes Manifests](kubernetes/)

## Screenshots

See [Project Screenshots](screenshots/README.md) for visual evidence of the implementation, including:

- Amazon EKS cluster and managed node group
- Amazon ECR image repository
- Successful GitHub Actions workflow
- Argo CD application synchronization
- Kubernetes deployment resources
- Running Java homepage

## Conclusion

This project demonstrates an automated CI/CD and GitOps deployment workflow on AWS. GitHub Actions builds and publishes application images, while Argo CD continuously synchronizes Kubernetes configurations from Git and deploys the application to Amazon EKS.

It demonstrates practical implementation of AWS cloud infrastructure, containerization, Kubernetes orchestration, CI/CD automation, and GitOps-based continuous delivery.

**Note:** The application is exposed through an internet-facing AWS Application Load Balancer using HTTP. HTTPS/TLS is not configured.

---

**Maintained by:** [Daniyal Hazari](https://github.com/Daniyal1Hazari)
