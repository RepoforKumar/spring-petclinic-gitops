# Architecture and component responsibilities

## High-level architecture

~~~mermaid
flowchart TD
    Dev[Developer] --> AppRepo[Spring PetClinic application repository]
    AppRepo --> Jenkins[Jenkins CI pipeline]
    Jenkins --> Tests[Maven build and tests]
    Tests --> Image[Docker image]
    Image --> ECR[Amazon ECR]
    Jenkins -. optional GitOps update .-> GitOps[GitOps repository on GitHub]
    GitOps --> Argo[Argo CD]
    Argo --> EKS[Amazon EKS cluster]
    subgraph Cluster[Amazon EKS]
      EKS --> Svc[ClusterIP Service]
      Svc --> VS[Istio VirtualService]
      DR[Istio DestinationRule] --> VS
      VS --> Stable[Stable v1 subset - weight 90]
      VS --> Canary[Canary v2 subset - weight 10]
      Stable --> Pods1[Stable Deployment - 2 pods]
      Canary --> Pods2[Canary Deployment - 1 pod]
      Istiod[istiod control plane] -. xDS configuration .-> Pods1
      Istiod -. xDS configuration .-> Pods2
    end
~~~

## Responsibilities

| Component | Responsibility |
|---|---|
| Jenkins | Builds and tests the application, builds the image and pushes it to ECR. |
| Amazon ECR | Stores versioned application container images. |
| GitOps repository | Stores the desired Kubernetes workload and Istio configuration. |
| Argo CD | Detects Git changes and reconciles cluster resources. |
| EKS | Runs the Kubernetes workloads. |
| Kubernetes Service | Provides an in-cluster service name and selects both application versions. |
| Istio VirtualService | Applies weighted routing to stable and canary subsets. |
| Istio DestinationRule | Defines subsets using pod labels. |
| istiod | Distributes service-mesh configuration to Envoy proxies. |
| Envoy sidecars | Enforce routing and proxy application traffic. |

## Request path

1. A client inside the mesh sends a request to the spring-petclinic Kubernetes Service.
2. The source workload's Envoy proxy handles the outbound request.
3. The VirtualService route selects the stable or canary subset according to configured weights.
4. The DestinationRule maps each subset to pods using the version label.
5. Traffic reaches the selected application pod through the mesh.

## Version labels and selectors

Both application pod templates have the shared label app: spring-petclinic, which is selected by the Kubernetes Service. The version label distinguishes the subsets:

- Stable: version: v1
- Canary: version: v2

The stable Deployment selector is based on the shared application label, while its pod template carries the v1 version label. The canary Deployment selector includes its v2 version label.

## GitOps boundary

Terraform provisions the EKS infrastructure separately. This repository contains the Argo CD Application definition, application Deployments, Service and Istio routing resources. Argo CD watches the configured branch and kubernetes/ path.

## Lab scope

The Istio minimal profile was used without installing an ingress gateway or creating a cloud load balancer. Canary validation was performed from a temporary test pod inside the cluster, avoiding an unnecessary public entry point.
