# Canary traffic rollback and promotion

The canary routing policy is managed declaratively in Git. Change kubernetes/virtual-service.yaml, commit and push the change, and let Argo CD reconcile the cluster.

## 1. Traffic-only rollback

To stop sending new traffic to the canary while leaving its Deployment available, set stable v1 to weight 100 and canary v2 to weight 0:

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
          weight: 100
        - destination:
            host: spring-petclinic
            subset: v2
          weight: 0
~~~

Commit and push:

~~~bash
git add kubernetes/virtual-service.yaml
git commit -m "Route all Spring PetClinic traffic to stable v1"
git push origin main
~~~

Argo CD is configured for automated synchronization. Verify reconciliation:

~~~bash
kubectl get application spring-petclinic -n argocd
kubectl get virtualservice spring-petclinic -n default -o yaml
~~~

Inspect the route loaded by an application proxy:

~~~bash
istioctl proxy-config routes APPLICATION_POD_NAME -n default --name 80 -o json
~~~

Replace APPLICATION_POD_NAME with a current application pod name. Confirm stable has weight 100 and canary has weight 0.

## 2. Remove the canary workload after traffic is shifted

Only after confirming traffic is no longer routed to v2, remove the canary Deployment manifest from Git:

~~~bash
git rm kubernetes/deployment-v2.yaml
git commit -m "Remove Spring PetClinic canary deployment"
git push origin main
~~~

Argo CD automated pruning can remove the resource from the cluster because the Application is configured with pruning. Confirm the Deployment is gone:

~~~bash
kubectl get deployment spring-petclinic-v2 -n default
~~~

Keep the DestinationRule and VirtualService consistent with the remaining workload. The v2 subset can be removed from the DestinationRule once no route references it. Make that cleanup as a separate Git change and verify Argo CD health.

## 3. Promote canary to stable

Promotion is a controlled change, not simply deleting the old Deployment.

A typical sequence is:

1. Validate the canary using application health, error rates and latency.
2. Increase canary weight gradually (for example, 10%, 25%, 50%, then 100%), observing application behavior at each stage.
3. Once the new version is accepted, update the stable Deployment manifest to the approved image and stable version label.
4. Reconcile and verify the stable Deployment rollout.
5. Remove the separate canary Deployment when it is no longer needed.
6. Simplify the VirtualService and DestinationRule to match the final stable workload.

Perform these changes through Git so that the repository remains the source of truth.

## Operational cautions

- A weight change affects new routing decisions; it does not terminate existing in-flight requests.
- A 100/0 traffic shift is a traffic rollback, not an application image rollback.
- Keep the canary Deployment available until the stable path is verified.
- Do not delete the v2 Deployment while a VirtualService still sends traffic to v2.
- Check Argo CD synchronization and health after each Git change.
- This lab does not include automated metric-based promotion or rollback. Add observability and explicit error-rate/latency thresholds before treating the process as production-ready.
