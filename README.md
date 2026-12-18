# Spring PetClinic — Kubernetes GitOps Repository

This repository contains the Kubernetes workload manifests for Spring PetClinic. Jenkins updates the container image tag here after publishing a new image to Amazon ECR. Argo CD watches the repository and automatically reconciles the manifests with the application running on Amazon EKS.

This repository manages the **application workload**, not the EKS cluster infrastructure.

## GitOps architecture

```mermaid
flowchart TD
    A[Jenkins CI pipeline] --> B[Build and push image to Amazon ECR]
    B --> C[Jenkins updates deployment.yaml]
    C --> D[Git commit pushed to this repository]
    D --> E[Argo CD watches main branch]
    E --> F[Compare Git desired state with EKS]
    F --> G[Apply Kubernetes manifests]
    G --> H[Spring PetClinic Deployment]
    H --> I[Two application pods]
    J[Service: ClusterIP port 80] --> I
```

Git is the source of truth for the Kubernetes application configuration. A successful Jenkins run changes the image reference in Git; Argo CD detects that change and applies it to the cluster.

## Repository structure

```text
.
├── argocd/
│   └── application.yaml
└── kubernetes/
    ├── deployment.yaml
    └── service.yaml
```

### Kubernetes resources

- **Deployment** — runs two Spring PetClinic replicas and specifies the ECR image, container port and image pull policy.
- **Service** — exposes the pods internally using a ClusterIP service on port 80, forwarding traffic to container port 8080.
- **Argo CD Application** — tells Argo CD to monitor the `kubernetes/` directory on the `main` branch and deploy it to the cluster's default namespace.

## Prerequisites

- An existing Amazon EKS cluster with a working `kubectl` context.
- Argo CD installed in the cluster.
- The cluster nodes must be able to pull the application image from the ECR repository. For a private ECR repository, configure the appropriate node or pod image-pull permissions.
- The image referenced in `kubernetes/deployment.yaml` must already exist in ECR.
- Git access from the cluster/Argo CD to this repository.

The EKS cluster and worker nodes are provisioned separately using Terraform. They are intentionally not defined in this GitOps repository. Jenkins and the Terraform infrastructure workflow are also configured separately.

## Install the Argo CD application

From a terminal with the correct cluster context:

```bash
kubectl apply -f argocd/application.yaml
```

This creates the Argo CD Application resource in the `argocd` namespace. The application points to this repository's `main` branch and the `kubernetes` path.

The configured automated sync policy enables:

- **Automated sync** — apply Git changes without manually starting a sync.
- **Prune** — remove resources that are deleted from the tracked manifests.
- **Self-heal** — reconcile live resource drift back to the declared Git state.

## How deployments happen

1. The application Jenkins pipeline builds and tests Spring PetClinic.
2. Jenkins builds a Docker image tagged with its build number and pushes it to Amazon ECR.
3. Jenkins checks out this repository, updates the image tag in `kubernetes/deployment.yaml`, commits and pushes the change.
4. Argo CD detects the new Git commit.
5. Argo CD applies the desired state to EKS.
6. Kubernetes performs the Deployment rollout and maintains the requested replicas.

For the demonstrated run, the deployment image was updated to the ECR image tag `10`, and the Argo CD Application reported **Synced** and **Healthy** with two application pods Ready.

## Verify the deployment

Check the Argo CD application:

```bash
kubectl get application spring-petclinic -n argocd
```

Check the pods:

```bash
kubectl get pods -n default -l app=spring-petclinic
```

Check the image configured on the Deployment:

```bash
kubectl get deployment spring-petclinic -o=jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
```

Temporarily access the application locally using port forwarding:

```bash
kubectl port-forward svc/spring-petclinic 8081:80
```

Then open [http://localhost:8081](http://localhost:8081). Keep the port-forward command running while testing.

## Making a manual change

For a manual deployment change, edit the relevant manifest in `kubernetes/` and commit/push it to the tracked branch. Argo CD will detect the change and reconcile the cluster. In the automated CI/CD flow, Jenkins performs the image-tag update and pushes the commit for you.

Avoid changing the live Deployment directly with `kubectl` as the normal deployment method: Argo CD is configured to self-heal from the Git source of truth.

## Infrastructure, security and cost boundaries

- Terraform provisions the EKS infrastructure separately; this repository contains application Kubernetes manifests only.
- Do not commit AWS credentials, Kubernetes secrets containing plaintext credentials, GitHub tokens or other sensitive values.
- Ensure ECR pull permissions are configured for the EKS worker nodes or the chosen pod identity mechanism.
- This is a learning/portfolio deployment, not a production-ready reference. Review network exposure, secrets management, resource requests/limits, probes, policies and availability requirements before production use.
- EKS nodes and related AWS services can incur charges while running. Clean up lab infrastructure when it is no longer needed.

## Related repositories

- [Application and Jenkins CI pipeline](https://github.com/RepoforKumar/spring-petclinic-devops)
- [Reusable Jenkins Shared Library](https://github.com/RepoforKumar/jenkins-shared-library)
