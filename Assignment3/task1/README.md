# Task 1 - Cluster Deployment and Investigation

## Setup
- `minikube start --driver=docker --nodes 2`
- Deployment `nginx-demo` with 3 replicas, exposed by a ClusterIP Service

## Files
- nginx-demo-deployment.yaml, nginx-demo-service.yaml
- Architecture.drawio and architecture.png (diagram)

## Key commands
- kubectl get nodes -o wide
- kubectl get pods -o wide
- kubectl describe deployment nginx-demo
- kubectl describe pod <pod-name>
- kubectl delete pod <pod-name>  (self-healing demo)

## IP details
| Item | Where to find it |
|---|---|
| Pod IP | `kubectl get pods -o wide` (IP column) |
| Node IP | `kubectl get nodes -o wide` (INTERNAL-IP) |
| Cluster IP | `kubectl get svc` (CLUSTER-IP) |
| Image | `kubectl describe pod` (Image line): nginx |

## Self-healing
The Deployment's ReplicaSet compares the desired state (3 replicas) with the actual state. When a pod is deleted, it creates a new one to restore 3.

## Architecture
![architecture](architecture.png)
