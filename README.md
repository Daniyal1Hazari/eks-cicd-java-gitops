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

## Repositories

- **Source Repository:** [eks-cicd-java-app](https://github.com/Daniyal1Hazari/eks-cicd-java-app)
- **GitOps Repository:** [eks-cicd-java-gitops](https://github.com/Daniyal1Hazari/eks-cicd-java-gitops)

## Documentation

- [GitOps Architecture](docs/architecture/gitops-architecture.md)
- [AWS IAM Documentation](docs/aws-iam/)
- [Deployment Guide](docs/deployment/deployment-guide.md)
- [Troubleshooting Guide](docs/deployment/troubleshooting.md)
- [Kubernetes Manifests](kubernetes/)

## Screenshots

Add actual project screenshots in the `screenshots/` directory to demonstrate:

- Amazon EKS cluster and node group
- Amazon ECR image repository
- Successful GitHub Actions workflow
- Argo CD application synchronization
- Kubernetes deployment
- Running Java homepage

## Conclusion

This project demonstrates an automated CI/CD and GitOps deployment workflow on AWS. GitHub Actions builds and publishes application images, while Argo CD continuously synchronizes Kubernetes configurations from Git and deploys the application to Amazon EKS.

It demonstrates practical implementation of AWS cloud infrastructure, containerization, Kubernetes orchestration, CI/CD automation, and GitOps-based continuous delivery.

---

**Maintained by:** [Daniyal Hazari](https://github.com/Daniyal1Hazari)
