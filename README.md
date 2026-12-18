# Pipeline-GitOps (early iteration)

> **This repository is no longer maintained.** It is an early iteration from October 2024. The complete, maintained project is **[GitOps-Driven-Python-Application-Deployment](https://github.com/BorchaniSalma/GitOps-Driven-Python-Application-Deployment)**. That project adds a CI pipeline, SHA-tagged images, Terraform, alerting and a DORA metrics dashboard.

A minimal GitOps setup: a small Flask app ("Salut ArgoCD") deployed to Kubernetes by **Argo CD**, which keeps the cluster in sync with a Git repository.

<!-- TODO(Salma): describe who built this and how. The Argo CD application and the image point to
the repository HamdaniSalem/Pipeline-GitOps (no longer public) and the image salemhamdani/pipeline-gitops. If this was a team project,
add a line such as "Built with Salem Hamdani" and say what your part was. -->

## Architecture

```mermaid
flowchart LR
    dev([Developer]) -->|docker build + push| hub[("Docker Hub<br/>salemhamdani/pipeline-gitops:latest")]
    dev -->|git push main| repo[("Git repository<br/>manifests")]
    argo["Argo CD<br/>auto-sync, prune, self-heal"] -->|watches| repo
    argo -->|applies| k8s["Kubernetes<br/>Deployment + Service"]
    hub -->|image pull| k8s
```

## Contents

| File | Description |
|---|---|
| `app.py` | Flask app on port 5000 |
| `Dockerfile` | Image for the app |
| `deployment.yaml`, `service.yaml` | Kubernetes Deployment (1 replica) and ClusterIP Service (port 80 → 5000) |
| `argocd-app.yaml` | Argo CD Application: syncs the repository root on `main` into the `default` namespace |

**Note:** `argocd-app.yaml` points to the repository `HamdaniSalem/Pipeline-GitOps`, which is no longer publicly available, and `deployment.yaml` uses the image `salemhamdani/pipeline-gitops`. To run this project, replace both with your own repository and image.

## How to run

**Requirements:**
- Docker
- A Kubernetes cluster (for example Minikube or kind)
- `kubectl`

1. **Install Argo CD:**

   ```bash
   kubectl create namespace argocd
   kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
   ```

2. **Build and push the image** to your own registry, then update `image:` in `deployment.yaml`:

   ```bash
   docker build -t <your-dockerhub-user>/pipeline-gitops:latest .
   docker push <your-dockerhub-user>/pipeline-gitops:latest
   ```

3. **Register the application.** Set `repoURL` in `argocd-app.yaml` to your repository first:

   ```bash
   kubectl apply -f argocd-app.yaml
   kubectl get applications -n argocd
   ```

4. **Open the app:**

   ```bash
   kubectl port-forward svc/flask-service 8080:80
   curl localhost:8080
   ```

## Known limitations

These are the reasons this iteration was replaced:

- **No CI.** The image is built and pushed by hand, and it always uses the `latest` tag. A new image therefore does not change Git, and Argo CD cannot tell that anything changed.
- **No monitoring, health probes or resource limits.**

The follow-up project addresses all of these.
