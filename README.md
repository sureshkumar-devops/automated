📦 Project Overview

This demo includes:
Application code (simple Kubernetes app)
GitHub Actions CI workflows (build + push + GitOps update)
GitOps repo manifests (Argo CD ApplicationSets + Rollouts configs)
Environment overlays (Dev, Staging, Prod)
Preview PR environment support (optional)

The pipeline will:

✔ Build Docker image
✔ Push to GitHub Container Registry
✔ Update image tag in GitOps repo
✔ Let Argo CD auto-sync manifests
✔ Roll out using Argo Rollouts strategies (blue-green, canary)


1) Repository Structure
A. Application Repo should be structured as follows:
automated/
├── src/                     # app source code
├── Dockerfile
├── .github/
│   └── workflows/
│       ├── backend-ci.yaml
│       ├── update-gitops.yaml
│       └── backend-pr-cleanup.yaml
├── k8s/
│   ├── base/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   └── overlays/
│       ├── dev/
│       ├── staging/
│       └── prod/
└── README.md

