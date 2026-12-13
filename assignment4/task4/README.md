# Task 4 - Kubernetes Cluster Upgrade

## Objective
Upgrade the Kubernetes cluster in-place from v1.32.13 to v1.33.13 while preserving existing workloads.

## Initial Version
Kubernetes v1.32.13

## Target Version
Kubernetes v1.33.13

## Upgrade Procedure
1. Created backup of Kubernetes configuration.
2. Saved workload information.
3. Configured the Kubernetes v1.33 apt repository.
4. Upgraded kubeadm to v1.33.13.
5. Checked the upgrade plan.
6. Applied the control plane upgrade.
7. Upgraded kubelet and kubectl to v1.33.13.
8. Restarted kubelet.
9. Verified node and application workloads.

## Verification
- Node ubuntu: Ready
- Kubernetes Server: v1.33.13
- Guestbook frontend: 2/2 Running
- Redis leader: 1/1 Running
- Monitoring components: Running

## Result
The Kubernetes cluster was successfully upgraded in-place to v1.33.13. Existing workloads remained operational after the upgrade.
