# Kubernetes GitOps Deployment on AWS EKS

## Project Overview

This project demonstrates an automated application deployment pipeline using Docker, GitHub Actions, Amazon ECR, Amazon EKS, Helm, and Argo CD.

The goal is to automate the process of building a Docker image, pushing it to Amazon ECR, updating the Kubernetes deployment configuration, and deploying the latest application version to EKS using GitOps.

## Architecture

```text
Developer
   |
   v
GitHub Repository
   |
   v
GitHub Actions
   |
   v
Build Docker Image
   |
   v
Amazon ECR
   |
   v
Update Helm Image Tag in Git
   |
   v
Argo CD
   |
   v
Amazon EKS
   |
   v
Running Application
```

## Technologies Used

- AWS EKS – Managed Kubernetes service
- Amazon ECR – Docker image registry
- Amazon EC2 – Kubernetes worker nodes
- Docker – Containerization
- Kubernetes – Container orchestration
- Helm – Kubernetes package management
- Argo CD – GitOps continuous delivery
- GitHub Actions – CI/CD automation
- Git and GitHub – Source code management
- AWS IAM OIDC – Secure GitHub Actions authentication

## Project Features

- Containerized a web application using Docker.
- Created an Amazon ECR repository to store Docker images.
- Configured GitHub Actions to automatically build and push images.
- Used GitHub OIDC for AWS authentication.
- Automated Helm image-tag updates in Git.
- Configured Argo CD to monitor the Git repository.
- Enabled automated synchronization of Kubernetes deployments.
- Deployed the application on Amazon EKS.
- Verified automatic application updates after a GitHub code change.

## CI/CD and GitOps Workflow

1. Developer updates application code and pushes it to GitHub.
2. GitHub Actions starts the CI/CD workflow.
3. Docker builds a new application image.
4. The image is pushed to Amazon ECR with a commit-based tag.
5. GitHub Actions updates the image tag in Helm values.
6. Argo CD detects the Git repository change.
7. Argo CD synchronizes the updated configuration with EKS.
8. Kubernetes deploys the updated application.

## Application Verification

The deployment was verified using:

```bash
kubectl get application eks-gitops-app -n argocd
kubectl get pods -n default
kubectl get deployment eks-gitops-app -n default
```

The application was also tested using:

```bash
kubectl port-forward svc/eks-gitops-app 8082:80
curl http://localhost:8082
```

A code change was pushed to GitHub, and the updated paragraph was successfully displayed by the running application after automated deployment.

## Repository Structure

```text
eks-gitops-project/
├── .github/
│   └── workflows/
│       └── ci.yml
├── app/
│   └── index.html
├── eks-gitops-chart/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
├── Dockerfile
├── deployment.yaml
├── service.yaml
├── eks-cluster.yaml
├── nodegroup.yaml
└── .gitignore
```

## Learning Outcomes

- Understanding Kubernetes and container orchestration.
- Building Docker images and publishing them to Amazon ECR.
- Creating automated CI/CD pipelines using GitHub Actions.
- Using IAM OIDC authentication.
- Managing Kubernetes resources using Helm.
- Implementing GitOps using Argo CD.
- Deploying and verifying applications on Amazon EKS.
- Troubleshooting deployment and synchronization issues.

## Cost and Security Notes

- AWS resources may incur charges, including EKS, EC2, load balancers, and storage.
- Review and delete project resources when they are no longer needed.
- Never commit AWS credentials, account IDs, private ARNs, passwords, or sensitive configuration.
- Use GitHub Actions OIDC instead of storing long-lived AWS access keys.
- Replace all example placeholders before using configuration files.

## Author

**Nawaz Ali Khan**

GitHub: [NawazAliKhan15](https://github.com/NawazAliKhan15)
