# Task 1 - Single-Node Kubernetes Cluster with kubeadm

## Objective
Create a single-node production-style Kubernetes cluster using kubeadm version 1.32.

## Components
- containerd container runtime
- kubeadm, kubelet and kubectl v1.32.13
- Kubernetes v1.32 apt repository
- Flannel Container Network Interface (CNI)
- Single control-plane node configured to run application workloads

## Setup and Deployment
1. Restarted containerd and verified that the service and CRI plugin were active.
2. Added the official Kubernetes v1.32 apt repository and its signing key.
3. Installed kubeadm, kubelet and kubectl v1.32.13.
4. Placed the Kubernetes packages on hold to prevent unintended upgrades.
5. Initialized the Kubernetes control plane using kubeadm.
6. Configured kubectl for the regular user.
7. Applied the Flannel network configuration:

```bash
kubectl apply -f kube-flannel.yml
```

8. Waited for the Flannel and Kubernetes system pods to become Running.
9. Removed the control-plane NoSchedule taint so application workloads could run on the single node.

## Verification
```bash
sudo systemctl status containerd
sudo systemctl status kubelet
kubeadm version
kubectl get nodes -o wide
kubectl get pods -n kube-system
kubectl describe node ubuntu
```

## Result
The single-node Kubernetes cluster was initialized successfully with kubeadm v1.32.13. Flannel networking was installed, the node `ubuntu` reached the `Ready` state, and the control-plane taint was removed to allow application workloads to be scheduled on the node.
