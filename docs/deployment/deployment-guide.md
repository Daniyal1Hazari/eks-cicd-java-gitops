# AWS EKS Java Application – Deployment Guide

## 1. Overview

This document describes the deployment workflow for the Java Homepage application on Amazon Elastic Kubernetes Service (EKS), using GitHub Actions for CI/CD and Argo CD for GitOps-based continuous delivery.

The deployment process separates application source code, container image management, and Kubernetes deployment configuration.

### Project details

| Component | Configuration |
|---|---|
| AWS Region | `ap-south-1` |
| EKS Cluster | `eks-project-cluster` |
| Kubernetes Version | `1.37` |
| Node Group | `eks-project-nodegroup` |
| Worker Nodes | 2 On-Demand `t3.medium` instances |
| Container Registry | Amazon ECR |
| ECR Repository | `eks-cicd-java-app` |
| Application | Java Homepage |
| Runtime | Java 21 |
| Deployment | Kubernetes |
| GitOps Tool | Argo CD `3.6.4` |
| Argo CD Namespace | `argocd` |
| Application Namespace | `default` |
| Application Replicas | 2 |

## 2. Architecture

The deployment follows this workflow:

```text
Developer
   |
   | Push application code
   v
GitHub Source Repository
   |
   v
GitHub Actions
   |
   +--> Validate and test Java application
   |
   +--> Build Docker image
   |
   +--> Authenticate to AWS using GitHub OIDC
   |
   +--> Push image to Amazon ECR
   |
   +--> Update image tag in GitOps repository
                    |
                    v
             GitOps Repository
                    |
                    v
                 Argo CD
                    |
                    | Automatic synchronization
                    v
                Amazon EKS
                    |
                    v
             Kubernetes Deployment
                    |
                    v
              Java Homepage Pods
                    |
                    v
              Kubernetes Service
                    |
                    v
               AWS ALB Ingress
                    |
                    v
                  Users
```

## 3. Prerequisites

Before deployment, ensure the following are available:

- AWS account with the required EKS, ECR, IAM, and networking resources.
- AWS CLI configured with appropriate access.
- `kubectl` installed and configured.
- Docker installed for local image-building and testing.
- Access to the application source repository.
- Access to the GitOps repository.
- GitHub Actions enabled.
- GitHub OIDC provider and IAM role configured.
- Argo CD installed in the EKS cluster.
- AWS Load Balancer Controller installed and configured.

## 4. Repository Structure

The GitOps repository stores Kubernetes deployment configuration separately from the application source code.

```text
eks-cicd-java-gitops/
│
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
│
├── policies/
│   └── aws-iam/
│       ├── eks-cluster-trust-policy.json
│       ├── eks-cluster-permissions-policy.json
│       ├── eks-nodegroup-trust-policy.json
│       ├── eks-nodegroup-permissions-policy.json
│       ├── alb-controller-trust-policy.json
│       └── alb-controller-permissions-policy.json
│
├── docs/
│   ├── architecture/
│   │   └── gitops-architecture.md
│   │
│   └── deployment/
│       ├── deployment-guide.md
│       └── troubleshooting.md
│
└── README.md
```

## 5. AWS Infrastructure

The application runs on an Amazon EKS cluster.

### EKS cluster

- Cluster name: `eks-project-cluster`
- Region: `ap-south-1`
- Kubernetes version: `1.37`

### Managed node group

- Node group: `eks-project-nodegroup`
- Instance type: `t3.medium`
- Capacity type: On-Demand
- Desired worker nodes: 2
- Worker nodes deployed across private subnets in `ap-south-1a` and `ap-south-1b`

### Amazon ECR

The application Docker image is stored in the private ECR repository:

```text
769455123537.dkr.ecr.ap-south-1.amazonaws.com/eks-cicd-java-app
```

## 6. CI/CD Workflow

The application source repository contains the GitHub Actions workflow.

When a developer pushes changes to the configured source branch, the pipeline performs the following operations:

1. Checks out the application source code.
2. Sets up the Java 21 environment.
3. Validates and tests the application using the project build configuration.
4. Builds the Docker image.
5. Authenticates to AWS using GitHub Actions OIDC.
6. Pushes the Docker image to Amazon ECR.
7. Updates the application image tag in the GitOps repository.

The pipeline uses an IAM role rather than storing long-lived AWS access keys in GitHub repository secrets.

## 7. GitOps Deployment with Argo CD

Argo CD continuously monitors the configured GitOps repository and its Kubernetes manifest path.

### Argo CD application configuration

| Setting | Value |
|---|---|
| Application Name | `java-homepage` |
| Namespace | `argocd` |
| GitOps Repository | `eks-cicd-java-gitops` |
| Manifest Path | `kubernetes` |
| Target Branch | `main` |
| Automated Sync | Enabled |
| Prune | Enabled |
| Self-Heal | Enabled |

When the GitOps repository receives an updated image tag, Argo CD detects the change and synchronizes the desired state with the EKS cluster.

### Synchronization behavior

- **Automated Sync:** Applies Git changes automatically.
- **Prune:** Removes resources that are no longer defined in Git.
- **Self-Heal:** Reconciles manual cluster changes with the Git-defined desired state.

## 8. Kubernetes Application Resources

The application is deployed using Kubernetes manifests stored in the `kubernetes/` directory.

### Deployment

The deployment resource is named:

```text
java-homepage
```

Configuration:

- Namespace: `default`
- Replicas: 2
- Container port: `8080`
- Image source: Private Amazon ECR repository
- Image pull policy: `Always`

The deployment also defines CPU and memory requests and limits.

### Service

The application is exposed internally through:

```text
java-homepage-service
```

Service configuration:

- Type: `ClusterIP`
- Service port: `80`
- Target port: `8080`

### Ingress

The application is exposed through an AWS Application Load Balancer using the AWS Load Balancer Controller.

Ingress configuration:

- Name: `java-homepage-ingress`
- Ingress class: `alb`
- Scheme: Internet-facing
- Listener: HTTP port `80`
- Backend: `java-homepage-service`

The current documented ingress configuration uses HTTP. HTTPS is not configured in this deployment description.

## 9. Deployment Verification

After synchronization, verify the application resources.

### Update kubeconfig

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name eks-project-cluster
```

### Verify cluster access

```bash
kubectl get nodes
```

### Verify deployment

```bash
kubectl get deployment java-homepage -n default
```

### Verify pods

```bash
kubectl get pods -n default -o wide
```

### Verify service

```bash
kubectl get service java-homepage-service -n default
```

### Verify ingress

```bash
kubectl get ingress java-homepage-ingress -n default
```

### Verify Argo CD application

```bash
kubectl get application java-homepage -n argocd
```

Check that the application reports:

- Sync Status: `Synced`
- Health Status: `Healthy`

### Inspect deployment rollout

```bash
kubectl rollout status deployment/java-homepage -n default
```

## 10. Rollback and Recovery

The GitOps repository is the source of truth for Kubernetes deployment configuration.

If a new application version causes problems:

1. Identify the last known working image tag.
2. Revert the relevant GitOps repository image-tag change.
3. Commit and push the corrected manifest.
4. Allow Argo CD to synchronize the desired state.
5. Verify the deployment rollout and application health.

To inspect rollout history:

```bash
kubectl rollout history deployment/java-homepage -n default
```

To inspect recent application events:

```bash
kubectl get events -n default --sort-by=.metadata.creationTimestamp
```

A direct Kubernetes rollback may be overwritten by Argo CD self-healing. Prefer reverting the GitOps change so that the repository and cluster remain consistent.

## 11. Security Considerations

- Use GitHub OIDC for GitHub Actions authentication to AWS.
- Avoid storing long-lived AWS credentials in GitHub repository secrets.
- Follow least-privilege IAM permissions.
- Keep worker nodes in private subnets.
- Use private Amazon ECR for container image storage.
- Keep Kubernetes deployment configuration under version control.
- Review IAM policies before applying changes.
- Restrict access to the EKS cluster and Argo CD administration interface.

## 12. Deployment Workflow Summary

| Stage | Tool / Service | Responsibility |
|---|---|---|
| Source control | GitHub | Application source management |
| CI/CD | GitHub Actions | Validate, build, and publish image |
| Authentication | AWS IAM OIDC | Secure GitHub-to-AWS authentication |
| Image storage | Amazon ECR | Private Docker image registry |
| Deployment configuration | GitOps repository | Store Kubernetes manifests |
| Continuous delivery | Argo CD | Synchronize Git state with EKS |
| Container orchestration | Amazon EKS | Run application workloads |
| External access | AWS ALB | Route HTTP traffic to the application |

## 13. Expected Outcome

After successful execution of the workflow:

- A source-code push triggers GitHub Actions.
- The Java application is validated and packaged into a Docker image.
- The image is pushed to private Amazon ECR.
- The GitOps repository receives the updated image tag.
- Argo CD detects the Git change and automatically synchronizes it.
- Amazon EKS deploys the updated application.
- The application is accessible through the AWS Application Load Balancer.

This implementation demonstrates automated CI/CD, GitOps-based deployment, container image management, Kubernetes orchestration, and AWS IAM OIDC integration.
