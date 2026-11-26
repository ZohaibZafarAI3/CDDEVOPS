# Task 7 - Troubleshooting Challenge

Two intentionally broken manifests, each with a fixed version.

## Broken manifest 1: wrong image tag
Files: `broken1.yaml` (broken), `broken1-fixed.yaml` (fixed)

| | |
|---|---|
| Issue | Pods stuck in ErrImagePull / ImagePullBackOff |
| Diagnosis | `kubectl describe pod -l app=broken1`, Events: `docker.io/library/nginx:1.99.99: not found` |
| Cause | Image tag 1.99.99 does not exist |
| Resolution | Changed the image to `nginx` and re-applied |

Type of failure: runtime. The API accepted the Deployment, but the pods could not start.

## Broken manifest 2: selector does not match template labels
Files: `broken2.yaml` (broken), `broken2-fixed.yaml` (fixed)

| | |
|---|---|
| Issue | `kubectl apply` rejected the Deployment |
| Diagnosis | Error: `selector does not match template labels` |
| Cause | `spec.selector.matchLabels` (app: broken2) differs from `spec.template.metadata.labels` (app: wrong-label) |
| Resolution | Used the same label in both places and re-applied |

Type of failure: validation. The API refused to create anything.

## Other issues fixed during the assignment
- All pods landed on the control plane: fixed with `kubectl cordon minikube` and a rollout restart
- ImagePullBackOff from a DNS error (`auth.docker.io`): Kubernetes retried and the pull succeeded
- MySQL crash, data directory not empty: cleared the hostPath folder and recreated the pod
- Slow image pulls: fixed with `minikube image load`
- Ingress addon timeout: pre-loaded the images and enabled the addon again
