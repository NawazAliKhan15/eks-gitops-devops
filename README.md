# Kubernetes GitOps Deployment on AWS EKS

## Project Overview

This project demonstrates an automated application deployment pipeline using Docker, GitHub Actions, Amazon ECR, Amazon EKS, Helm, and Argo CD.

The goal is to automate the complete deployment process: building a Docker image, pushing it to Amazon ECR, updating Kubernetes deployment configuration, and deploying the latest application version to EKS using GitOps.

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

- **AWS EKS** – Managed Kubernetes service
- **Amazon ECR** – Docker image registry
- **Amazon EC2** – Kubernetes worker nodes
- **Docker** – Application containerization
- **Kubernetes** – Container orchestration
- **Helm** – Kubernetes package management
- **Argo CD** – GitOps continuous delivery
- **GitHub Actions** – CI/CD automation
- **Git and GitHub** – Source code management
- **AWS IAM OIDC** – Secure GitHub Actions authentication

## Project Features

- Containerized a web application using Docker.
- Created an Amazon ECR repository to store Docker images.
- Configured GitHub Actions to automatically build and push Docker images.
- Used GitHub OIDC for secure AWS authentication.
- Automated Helm image-tag updates in Git.
- Configured Argo CD to monitor the Git repository.
- Enabled automated synchronization of Kubernetes deployments.
- Deployed the application on Amazon EKS.
- Verified automatic application updates after a GitHub code change.

## CI/CD and GitOps Workflow

1. Developer updates application code and pushes it to GitHub.
2. GitHub Actions automatically starts the CI/CD workflow.
3. Docker builds a new application image.
4. The image is pushed to Amazon ECR with a commit-based tag.
5. GitHub Actions updates the image tag in Helm values.
6. Argo CD detects the Git repository change.
7. Argo CD synchronizes the updated configuration with EKS.
8. Kubernetes deploys the updated application.

## Project Screenshots

Screenshots documenting the project setup, CI/CD pipeline, Kubernetes deployment, and application verification are available here:

**[View Project Screenshots](screenshots/)**

## Application Verification

The deployment was verified using the following commands:

```bash
kubectl get application eks-gitops-app -n argocd
kubectl get pods -n default
kubectl get deployment eks-gitops-app -n default
```

The application was tested using port forwarding:

```bash
kubectl port-forward svc/eks-gitops-app 8083:80
```

Then access the application locally:

```text
http://localhost:8083
```

A code change was pushed to GitHub, and the updated application content was successfully displayed after the automated deployment.

## Repository Structure

```text
eks-gitops-devops/
├── .github/
│   └── workflows/
│       └── ci.yml
├── app/
│   └── index.html
├── eks-gitops-chart/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
├── screenshots/
├── Dockerfile
├── deployment.yaml
├── service.yaml
├── eks-cluster.yaml
├── nodegroup.yaml
├── .gitignore
└── README.md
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
- Replace example placeholders before using configuration files.
- Review screenshots before publishing to ensure they do not expose sensitive AWS information.

## Author

**Nawaz Ali Khan**

GitHub: [NawazAliKhan15](https://github.com/NawazAliKhan15)
