# Spring PetClinic on Amazon EKS — GitOps, Istio and Canary Deployment

A hands-on DevOps portfolio project demonstrating CI/CD, Kubernetes GitOps delivery and Istio-based canary traffic management on Amazon EKS.

Jenkins builds and tests the Java application, publishes container images to Amazon ECR, and can update the stable workload image reference in this GitOps repository. Argo CD reconciles the Kubernetes manifests from Git. Istio manages traffic between the stable and canary application versions.

## Project highlights

- Jenkins CI pipeline with a reusable Jenkins Shared Library.
- Docker image build and publishing to Amazon ECR.
- GitOps-based Kubernetes deployment using GitHub and Argo CD.
- Istio service mesh with Envoy sidecar injection.
- Stable and canary Spring PetClinic Deployments running simultaneously.
- 90/10 weighted traffic routing using Istio VirtualService and DestinationRule.
- Live validation with 100 HTTP requests and zero failed requests.

## Architecture

See [docs/architecture.md](docs/architecture.md) for the architecture diagram and component responsibilities.

~~~mermaid
flowchart TD
    A[Developer changes application] --> B[Jenkins CI pipeline]
    B --> C[Build and test]
    C --> D[Build container image]
    D --> E[Amazon ECR]
    E --> F[Optional Jenkins GitOps image update]
    F --> G[GitHub GitOps repository]
    G --> H[Argo CD]
    H --> I[Amazon EKS]
    subgraph EKS[Amazon EKS cluster]
      I --> J[Spring PetClinic ClusterIP Service]
      J --> K[Istio VirtualService]
      K --> L[90 percent stable v1]
      K --> M[10 percent canary v2]
      L --> N[Stable Deployment pods]
      M --> O[Canary Deployment pod]
      P[Istio DestinationRule subsets] --> K
      Q[istiod control plane] -. configures .-> N
      Q -. configures .-> O
    end
~~~

## Technology stack

| Area | Technology |
|---|---|
| Application | Spring PetClinic, Java |
| Build and CI | Jenkins, Maven |
| Pipeline reuse | Jenkins Shared Library |
| Containerization | Docker |
| Image registry | Amazon ECR |
| Kubernetes | Amazon EKS |
| GitOps source of truth | GitHub |
| Continuous delivery | Argo CD |
| Service mesh | Istio |
| Traffic management | Envoy, VirtualService, DestinationRule |
| Infrastructure provisioning | Terraform |

## Repository structure

~~~text
.
├── argocd/
│   └── application.yaml
├── kubernetes/
│   ├── deployment.yaml
│   ├── deployment-v2.yaml
│   ├── destination-rule.yaml
│   ├── service.yaml
│   └── virtual-service.yaml
├── docs/
│   ├── architecture.md
│   ├── canary-deployment.md
│   └── rollback.md
└── README.md
~~~

## Workload design

Both Deployments share the application label app=spring-petclinic so that the Kubernetes Service selects endpoints from both versions. Their pod templates carry distinct version labels, which Istio uses to identify subsets.

| Workload | Subset | Replicas | Demonstrated ECR image |
|---|---|---:|---|
| spring-petclinic | v1 (stable) | 2 | Tag 10 |
| spring-petclinic-v2 | v2 (canary) | 1 | Tag 12 |

The Service is an internal ClusterIP service on port 80 and forwards to the application container port 8080. No public load balancer or Istio ingress gateway was required for the internal canary traffic test.

## CI/CD and GitOps workflow

1. Application changes are pushed to the application repository.
2. Jenkins checks out the source, builds the application and runs its tests.
3. Jenkins builds a Docker image and pushes it to Amazon ECR.
4. When the Jenkins UPDATE_GITOPS parameter is enabled, the pipeline can update the stable Deployment image reference in this repository and push a Git commit.
5. Argo CD watches the configured Git branch and kubernetes path.
6. Argo CD synchronizes the desired Kubernetes state to EKS.
7. Kubernetes manages the Deployment replicas and rolling updates.
8. Istio sidecars enforce the configured service-mesh routing policy.

The canary Deployment and Istio routing resources are maintained declaratively in this repository. The Jenkins build that produced the demonstrated tag 12 image did not update GitOps because UPDATE_GITOPS was disabled; the canary workload was introduced through the GitOps manifests.

## Istio traffic management

- DestinationRule defines the v1 and v2 subsets using the pod version labels.
- VirtualService routes requests for spring-petclinic to those subsets.
- The demonstrated weights are 90 for v1 and 10 for v2.
- Envoy sidecars receive the routing configuration from istiod.

A routing weight is a proportion, not a guarantee that every small batch will have the exact same percentage.

See [docs/canary-deployment.md](docs/canary-deployment.md) for configuration details and validation commands.

## Validation evidence

The implementation was validated on the EKS cluster:

- Argo CD Application reported Synced and Healthy.
- Stable Deployment had two available replicas.
- Canary Deployment had one available replica.
- Application pods ran with their Envoy sidecars (2/2 Ready).
- istioctl proxy-status showed the application proxies connected to istiod with CDS, LDS, EDS and RDS configuration.
- Envoy route inspection showed weighted clusters configured as v1=90 and v2=10.
- A temporary in-mesh test pod sent 100 HTTP requests to the service.

### Observed live traffic sample

| Response | Requests | Observed share |
|---|---:|---:|
| Stable v1 | 92 | 92% |
| Canary v2 | 8 | 8% |
| Failed | 0 | 0% |
| Total | 100 | 100% |

The 92/8 observation is a sample from 100 requests and is consistent with the configured 90/10 routing. It does not mean the configured weights were changed to 92/8. The temporary test pod was deleted after the test.

## Useful commands

Check the Argo CD Application:

~~~bash
kubectl get application spring-petclinic -n argocd
~~~

Check Deployments and pods:

~~~bash
kubectl get deployments -n default
kubectl get pods -n default -l app=spring-petclinic --show-labels
~~~

Check Istio resources:

~~~bash
kubectl get pods -n istio-system
kubectl get destinationrule,virtualservice -n default
istioctl proxy-status
~~~

Inspect the loaded route configuration (replace the pod name with a current application pod):

~~~bash
istioctl proxy-config routes <application-pod-name> -n default
istioctl proxy-config routes <application-pod-name> -n default --name 80 -o json
~~~

## Deployment and rollback

Canary traffic weights are managed in Git through kubernetes/virtual-service.yaml. Change the weights, commit and push the manifest, then allow Argo CD to reconcile the cluster.

For a quick traffic rollback, set stable v1 to weight 100 and canary v2 to weight 0. This stops routing new requests to the canary but leaves the canary Deployment running. See [docs/rollback.md](docs/rollback.md) for the distinction between traffic rollback and workload removal.

## Prerequisites

- An existing Amazon EKS cluster and a correctly configured kubectl context.
- AWS CLI access and permissions to publish and pull images from ECR.
- Jenkins configured for the application build and image publishing.
- Argo CD installed in the cluster and connected to this repository.
- Istio installed in the cluster.
- Git access for Jenkins and Argo CD.

Terraform provisions the EKS infrastructure separately. This repository manages application workloads and GitOps configuration, not the underlying EKS infrastructure.

## Security, reliability and cost notes

This is a learning and portfolio project, not a production-ready deployment blueprint. Before production use, review resource requests and limits, health probes, secrets management, workload identity, network policies, authorization policies, TLS, ingress exposure, observability, automated canary analysis, availability requirements and rollback automation.

Never commit AWS credentials, access tokens or plaintext production secrets. EKS nodes and related AWS services can incur charges while running; shut down lab infrastructure when it is no longer required.

## Related repositories

- [Spring PetClinic application and Jenkins pipeline](https://github.com/RepoforKumar/spring-petclinic-devops)
- [Jenkins Shared Library](https://github.com/RepoforKumar/jenkins-shared-library)

## Project outcome

This project demonstrates an end-to-end workflow combining application CI, container image publishing, GitOps-based Kubernetes delivery, service mesh configuration and live canary traffic validation on Amazon EKS.

## Step-by-step working method — deploy and validate the canary

This repository is the Kubernetes desired-state source of truth. Apply the Argo CD Application once; after that, make workload and routing changes through Git rather than applying individual workload manifests manually.

1. **Prepare the cluster.** Use an existing EKS cluster with `kubectl` configured. Argo CD and Istio must already be installed, and the `default` namespace must have Istio sidecar injection enabled.

   ```bash
   kubectl config current-context
   kubectl get nodes
   kubectl get pods -n argocd
   kubectl get pods -n istio-system
   ```

2. **Register this Git repository with Argo CD** by applying the checked-in Application manifest:

   ```bash
   kubectl apply -f argocd/application.yaml
   ```

   The Application watches the `main` branch and the `kubernetes/` path. Automated sync, self-heal and pruning are enabled in the manifest.

3. **Wait for reconciliation and inspect the application:**

   ```bash
   kubectl get application spring-petclinic -n argocd
   kubectl get deployments,pods,services -n default
   kubectl get destinationrule,virtualservice -n default
   ```

   Confirm the stable and canary Deployments become available and the application pods have their Envoy sidecars.

4. **Check the service-mesh data plane:**

   ```bash
   istioctl proxy-status
   kubectl get pods -n default -l app=spring-petclinic --show-labels
   ```

   Inspect the route configuration on a current application pod using the commands in [the canary deployment guide](docs/canary-deployment.md). The intended weights in the checked-in VirtualService are 90 for v1 and 10 for v2.

5. **Run the in-mesh traffic test.** Follow the temporary test-pod procedure in [docs/canary-deployment.md](docs/canary-deployment.md). The recorded 100-request sample returned 92 stable responses, 8 canary responses and zero failures; a different sample can vary.

6. **Change or roll back traffic through Git.** Edit `kubernetes/virtual-service.yaml`, commit and push. For a traffic-only rollback, set v1 to 100 and v2 to 0, then confirm Argo CD sync and inspect the route loaded by Envoy. See [docs/rollback.md](docs/rollback.md) before removing the canary Deployment.

7. **Clean up deliberately.** Remove the Argo CD Application and workloads only when the lab is finished and you understand the effect of automated pruning. The EKS cluster and its AWS infrastructure are managed separately by Terraform; this repository does not create or destroy the cluster.

Never commit AWS credentials, kubeconfig files or plaintext secrets. The project is a learning implementation; automated metric-based promotion and rollback are not included.

