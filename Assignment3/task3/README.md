# Task 3 - Scheduling, Affinity and Failure Recovery

## Files
- hello-deployment.yaml: original file from the teacher (pod anti-affinity)
- hello-deployment_updated.yaml: anti-affinity removed, `nodeSelector: disktype: ssd` added
- hello-deployment_resources.yaml: same as updated, plus resource requests and limits

## Field explanation (hello-deployment.yaml)
- kind: Deployment, manages pods through a ReplicaSet
- replicas: 2, the desired number of pods
- strategy: RollingUpdate with maxUnavailable 100%, so all old pods can be replaced at once
- spec.template.spec.affinity: podAntiAffinity (required) with topologyKey kubernetes.io/hostname, so no two `app: hello` pods share a node
- spec.template.spec.containers: container `hello-from`, image pbitty/hello-from:latest, port 80

## Steps
1. Deployed the original file: the 2 pods ran on different nodes
2. Deleted the deployment and confirmed no pods were running
3. Labeled the worker: `kubectl label nodes minikube-m02 disktype=ssd`
4. Viewed labels: `kubectl get nodes --show-labels`
5. Removed the affinity block and added the nodeSelector: both pods now run on minikube-m02
6. Investigated resources: `kubectl describe node minikube-m02`
7. Added requests (100m CPU, 64Mi memory) and limits (200m CPU, 128Mi memory)
8. Drained the worker: `kubectl drain minikube-m02 --ignore-daemonsets --delete-emptydir-data`

## Failure recovery
After the drain, the replacement pods stayed Pending. The event said: 1 node did not match the node selector, 1 node was unschedulable. After `kubectl uncordon minikube-m02`, the scheduler placed both pods on the worker and they became Running. The pods are pinned to one node, which is a single point of failure.

## Resources
Requests are what the scheduler reserves for a pod. Limits are the maximum the pod may use. With both set, the QoS class is Burstable.
