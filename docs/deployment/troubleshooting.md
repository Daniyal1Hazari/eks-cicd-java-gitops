# AWS EKS Java Application – Troubleshooting Guide

## 1. Overview

This document provides troubleshooting procedures for common issues in the AWS EKS Java CI/CD and GitOps deployment.

The project uses:

- GitHub Actions for CI/CD
- Amazon ECR for container image storage
- Amazon EKS for Kubernetes orchestration
- Argo CD for GitOps continuous delivery
- AWS Load Balancer Controller for external application access

The troubleshooting process follows:

1. Identify the problem.
2. Collect diagnostic information.
3. Identify the likely root cause.
4. Apply the appropriate corrective action.
5. Verify recovery.

## 2. Troubleshooting Architecture

```text
Developer Push
      |
      v
GitHub Actions
      |
      | Build / Test / Push
      v
Amazon ECR
      |
      | Image Tag Update
      v
GitOps Repository
      |
      v
Argo CD
      |
      | Synchronization
      v
Amazon EKS
      |
      +---- Deployment / Pods
      |
      +---- Service
      |
      +---- Ingress / AWS ALB
```

## 3. GitHub Actions Troubleshooting

### Problem: GitHub Actions workflow fails

**Possible causes:**

- Java build or test failure.
- Incorrect workflow configuration.
- Missing GitHub permissions.
- AWS OIDC authentication failure.
- ECR authorization failure.
- GitOps repository update failure.

**Diagnostic steps:**

1. Open the application source repository.
2. Navigate to the Actions tab.
3. Open the failed workflow run.
4. Identify the first failing job and step.
5. Review the error message in the logs.

**Corrective actions:**

- Verify the Java version configured in the workflow.
- Check the Maven build and test output.
- Confirm the workflow has the required GitHub token permissions.
- Verify the GitHub OIDC trust relationship.
- Confirm that the IAM role permits the required ECR operations.
- Check that the GitOps repository update credentials and permissions are correct.

**Verification:**

Run the workflow again and confirm that all jobs complete successfully.

## 4. AWS OIDC Authentication Troubleshooting

### Problem: GitHub Actions cannot assume the AWS IAM role

**Possible causes:**

- OIDC provider is missing.
- Incorrect IAM role trust policy.
- Incorrect GitHub repository or branch condition.
- Missing `id-token: write` permission.
- Incorrect role ARN in workflow configuration.

**Diagnostic steps:**

Review the GitHub Actions workflow permissions:

```yaml
permissions:
  id-token: write
  contents: read
```

Review the IAM role trust relationship in the AWS IAM console.

**Corrective actions:**

- Confirm the GitHub OIDC provider exists in AWS IAM.
- Verify the audience is `sts.amazonaws.com`.
- Verify the subject condition matches the intended repository and branch.
- Confirm the workflow uses the correct IAM role ARN.
- Ensure the workflow requests an OIDC token.

**Verification:**

The GitHub Actions AWS authentication step should complete successfully without requiring long-lived AWS access keys.

## 5. Amazon ECR Troubleshooting

### Problem: Docker image push fails

**Possible causes:**

- ECR authentication failure.
- Incorrect repository URI.
- Missing ECR permissions.
- Incorrect AWS region.
- Image build failure.

**Diagnostic commands:**

Authenticate to ECR:

```bash
aws ecr get-login-password \
  --region ap-south-1 \
  | docker login \
      --username AWS \
      --password-stdin \
      769455123537.dkr.ecr.ap-south-1.amazonaws.com
```

List repository images:

```bash
aws ecr describe-images \
  --repository-name eks-cicd-java-app \
  --region ap-south-1
```

**Corrective actions:**

- Verify the ECR repository exists.
- Confirm the repository URI and region.
- Check the IAM role's ECR permissions.
- Confirm the image was built successfully.
- Verify the image tag used by the pipeline.

## 6. EKS Cluster Access Troubleshooting

### Problem: kubectl cannot connect to the EKS cluster

**Possible causes:**

- Incorrect kubeconfig.
- Incorrect AWS region or cluster name.
- Missing AWS authentication permissions.
- Network connectivity problems.
- Kubernetes access permissions are missing.

**Corrective command:**

```bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name eks-project-cluster
```

**Verification:**

```bash
kubectl get nodes
```

**Corrective actions:**

- Verify the cluster name and region.
- Confirm the AWS CLI identity.
- Check the IAM principal's EKS access configuration.
- Verify network connectivity to the EKS API endpoint.

## 7. Kubernetes Pod Troubleshooting

### Problem: Pods are stuck in Pending

**Possible causes:**

- Insufficient CPU or memory.
- Node capacity constraints.
- Scheduling restrictions.
- Unavailable worker nodes.

**Diagnostic commands:**

```bash
kubectl get pods -n default -o wide
kubectl describe pods -n default
kubectl get nodes
kubectl describe nodes
```

**Corrective actions:**

- Inspect pod scheduling events.
- Check available node resources.
- Verify node readiness.
- Review resource requests and limits.
- Resolve any scheduling constraints.

### Problem: Pods enter CrashLoopBackOff

**Possible causes:**

- Application startup failure.
- Incorrect environment variables.
- Application configuration errors.
- Container process exits unexpectedly.

**Diagnostic commands:**

```bash
kubectl get pods -n default
kubectl logs <POD_NAME> -n default
kubectl logs <POD_NAME> -n default --previous
kubectl describe pod <POD_NAME> -n default
```

**Corrective actions:**

- Inspect application logs.
- Verify application configuration.
- Check container startup behavior.
- Confirm the application listens on port `8080`.
- Correct the application issue and publish a new image.

### Problem: ImagePullBackOff

**Possible causes:**

- Incorrect ECR image URI.
- Image tag does not exist.
- Worker node permissions are insufficient.
- ECR network connectivity is unavailable.

**Diagnostic commands:**

```bash
kubectl describe pod <POD_NAME> -n default
```

Check the image configured in the deployment:

```bash
kubectl get deployment java-homepage \
  -n default \
  -o jsonpath='{.spec.template.spec.containers[0].image}'
```

**Corrective actions:**

- Verify the image exists in ECR.
- Confirm the GitOps image tag.
- Check worker node ECR pull permissions.
- Verify the worker nodes can reach ECR and its required network endpoints.

## 8. Kubernetes Deployment Troubleshooting

### Problem: Deployment rollout does not complete

**Diagnostic commands:**

```bash
kubectl get deployment java-homepage -n default

kubectl rollout status \
  deployment/java-homepage \
  -n default

kubectl describe deployment java-homepage -n default

kubectl get replicasets -n default
```

**Corrective actions:**

- Inspect pod events.
- Check image availability.
- Review resource limits.
- Inspect application startup logs.
- Confirm the desired replica count can be scheduled.

### Problem: Application is not accessible through the Service

**Diagnostic commands:**

```bash
kubectl get service java-homepage-service -n default

kubectl get endpoints java-homepage-service -n default

kubectl get pods -n default --show-labels
```

**Corrective actions:**

- Verify Service selectors match the pod labels.
- Confirm the application container listens on port `8080`.
- Verify Service port `80` maps to target port `8080`.
- Confirm healthy pod endpoints are available.

## 9. Argo CD Troubleshooting

### Problem: Argo CD application is OutOfSync

**Possible causes:**

- GitOps repository changes have not been synchronized.
- Manifest errors.
- Incorrect repository URL or target branch.
- Incorrect manifest path.

**Diagnostic commands:**

```bash
kubectl get application java-homepage -n argocd

kubectl describe application java-homepage -n argocd
```

**Corrective actions:**

- Verify the GitOps repository URL.
- Confirm the target branch is `main`.
- Confirm the manifest path is `kubernetes`.
- Validate Kubernetes manifests.
- Inspect Argo CD application events and conditions.

### Problem: Argo CD application is Degraded or Unhealthy

**Diagnostic commands:**

```bash
kubectl get application java-homepage -n argocd

kubectl get pods -n default

kubectl get events -n default \
  --sort-by=.metadata.creationTimestamp
```

**Corrective actions:**

- Identify the unhealthy Kubernetes resource.
- Inspect its events and logs.
- Fix the underlying Kubernetes or application issue.
- Verify Argo CD reports `Healthy` after reconciliation.

### Important: GitOps self-healing

The application has automated synchronization, pruning, and self-healing enabled.

Avoid making permanent deployment changes directly in the cluster. Update the GitOps repository instead, because Argo CD can reconcile manual changes back to the repository-defined state.

## 10. AWS Load Balancer Controller Troubleshooting

### Problem: ALB is not provisioned

**Possible causes:**

- AWS Load Balancer Controller is unhealthy.
- Incorrect Ingress annotations.
- Subnet discovery or subnet configuration problems.
- IAM permissions are insufficient.
- Security-group or network configuration issues.

**Diagnostic commands:**

```bash
kubectl get ingress -n default

kubectl describe ingress java-homepage-ingress -n default

kubectl get pods -n kube-system

kubectl logs \
  -n kube-system \
  deployment/aws-load-balancer-controller
```

**Corrective actions:**

- Verify the controller is running.
- Inspect controller logs.
- Check the controller's IAM role and permissions.
- Verify the Ingress class is `alb`.
- Check the configured subnet IDs and their tags.
- Review AWS security groups and load balancer events.

### Problem: ALB exists but application is inaccessible

**Diagnostic steps:**

1. Check the Ingress address.
2. Inspect the ALB target group health.
3. Verify the Service and pod endpoints.
4. Review security-group rules.
5. Check the backend port and application health.

**Commands:**

```bash
kubectl get ingress java-homepage-ingress -n default

kubectl get service java-homepage-service -n default

kubectl get endpoints java-homepage-service -n default
```

## 11. Rollback and Recovery

The GitOps repository is the source of truth for the Kubernetes deployment.

If a newly deployed application image causes an issue:

1. Identify the last known working image tag.
2. Revert the image-tag change in the GitOps repository.
3. Commit and push the correction.
4. Allow Argo CD to synchronize the corrected manifest.
5. Verify the Kubernetes deployment and pod health.

**Inspect rollout history:**

```bash
kubectl rollout history deployment/java-homepage -n default
```

**Check rollout status:**

```bash
kubectl rollout status deployment/java-homepage -n default
```

**Inspect recent events:**

```bash
kubectl get events -n default \
  --sort-by=.metadata.creationTimestamp
```

## 12. Useful Diagnostic Commands

| Purpose | Command |
|---|---|
| View cluster nodes | `kubectl get nodes` |
| View application pods | `kubectl get pods -n default` |
| View deployments | `kubectl get deployments -n default` |
| View Services | `kubectl get services -n default` |
| View Ingress | `kubectl get ingress -n default` |
| View pod logs | `kubectl logs <POD_NAME> -n default` |
| Describe a pod | `kubectl describe pod <POD_NAME> -n default` |
| View events | `kubectl get events -n default` |
| Check rollout | `kubectl rollout status deployment/java-homepage -n default` |
| View Argo CD app | `kubectl get application java-homepage -n argocd` |

## 13. Troubleshooting Best Practices

- Start with the first failing component in the deployment workflow.
- Inspect events and logs before changing configurations.
- Avoid changing multiple components simultaneously.
- Preserve working Kubernetes manifests before making changes.
- Use Git commits to track deployment configuration changes.
- Prefer Git-based rollback over permanent manual cluster changes.
- Verify recovery after each corrective action.
- Never expose AWS credentials, tokens, or other secrets in troubleshooting logs or documentation.

## 14. Final Verification Checklist

- [ ] GitHub Actions workflow completes successfully.
- [ ] Docker image is available in Amazon ECR.
- [ ] GitOps repository contains the correct image tag.
- [ ] Argo CD application reports `Synced`.
- [ ] Argo CD application reports `Healthy`.
- [ ] EKS worker nodes report `Ready`.
- [ ] Both Java application replicas are running.
- [ ] Kubernetes Service has healthy endpoints.
- [ ] AWS ALB Ingress has an assigned address.
- [ ] Application is reachable through the configured HTTP endpoint.

## 15. Conclusion

This troubleshooting guide provides a systematic approach to diagnosing and resolving issues across the AWS EKS Java CI/CD and GitOps deployment.

Following the diagnostic, corrective, and verification procedures helps maintain deployment reliability, consistent GitOps state, and application availability.
