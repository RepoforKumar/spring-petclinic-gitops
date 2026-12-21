# Istio canary deployment

This document explains the stable/canary workload design, Istio routing configuration and validation performed on the EKS cluster.

## Workload versions

| Kubernetes Deployment | Istio subset | Replicas | Demonstrated ECR image |
|---|---|---:|---|
| spring-petclinic | v1 (stable) | 2 | Tag 10 |
| spring-petclinic-v2 | v2 (canary) | 1 | Tag 12 |

Both pod templates use app: spring-petclinic. Their version labels distinguish the stable and canary subsets. The Service selects the shared application label, so both versions are service endpoints.

## DestinationRule

The DestinationRule in kubernetes/destination-rule.yaml defines two subsets:

~~~yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: spring-petclinic
  namespace: default
spec:
  host: spring-petclinic
  subsets:
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2
~~~

## VirtualService

The VirtualService in kubernetes/virtual-service.yaml sends 90% of routed traffic to stable v1 and 10% to canary v2:

~~~yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: spring-petclinic
  namespace: default
spec:
  hosts:
    - spring-petclinic
  http:
    - route:
        - destination:
            host: spring-petclinic
            subset: v1
          weight: 90
        - destination:
            host: spring-petclinic
            subset: v2
          weight: 10
~~~

Weights describe the intended distribution across requests; a short sample will not necessarily produce an exact 90/10 count.

## Verify the resources

~~~bash
kubectl get deployments -n default
kubectl get pods -n default -l app=spring-petclinic --show-labels
kubectl get svc spring-petclinic -n default
kubectl get destinationrule,virtualservice -n default
~~~

Check sidecars and control-plane synchronization:

~~~bash
istioctl proxy-status
~~~

Inspect routes loaded by an application proxy:

~~~bash
istioctl proxy-config routes APPLICATION_POD_NAME -n default
istioctl proxy-config routes APPLICATION_POD_NAME -n default --name 80 -o json
~~~

Replace APPLICATION_POD_NAME with a current application pod name. The route output should show weighted clusters for v1 and v2 with weights 90 and 10.

## Live in-mesh traffic test

A temporary pod in the injection-enabled default namespace was used. It was created with:

~~~bash
kubectl run canary-traffic-test --image=curlimages/curl:8.12.1 --restart=Never --command -- sleep 3600
kubectl wait --for=condition=Ready pod/canary-traffic-test --timeout=120s
kubectl get pod canary-traffic-test
~~~

The pod reached 2/2 Ready, with its application container and injected Envoy sidecar.

The following command issued 100 requests and counted responses containing the canary banner:

~~~bash
kubectl exec canary-traffic-test -c canary-traffic-test -- sh -c 'v1=0; v2=0; failed=0; for i in $(seq 1 100); do body=$(curl -fsS --max-time 5 http://spring-petclinic/ 2>/dev/null) || { failed=$((failed+1)); continue; }; if echo "$body" | grep -q "CANARY VERSION: V2"; then v2=$((v2+1)); else v1=$((v1+1)); fi; done; echo "Total requests: 100"; echo "Stable v1 responses: $v1"; echo "Canary v2 responses: $v2"; echo "Failed requests: $failed"'
~~~

Observed result:

| Response type | Count | Sample percentage |
|---|---:|---:|
| Stable v1 | 92 | 92% |
| Canary v2 | 8 | 8% |
| Failed | 0 | 0% |

This is a 100-request sample. The configured route remains 90/10; random variation is expected in finite samples.

The temporary test pod was removed after validation:

~~~bash
kubectl delete pod canary-traffic-test
~~~

## What this validates

- Both versions were available behind the same Kubernetes Service.
- Istio sidecar injection was active for the application and test pod.
- Envoy proxies had received the route configuration.
- Live requests reached both stable and canary application versions.
- All 100 test requests succeeded.

This test demonstrates weighted routing, not automated canary analysis. Production promotion should additionally consider application metrics, error rates, latency and explicit rollback thresholds.
