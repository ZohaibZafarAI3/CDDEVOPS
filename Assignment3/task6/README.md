# Task 6 - Services and Ingress

## Files
- web-app.yaml: Deployment `web-app` (nginx, 2 replicas) and ClusterIP Service `web-clusterip`
- web-nodeport.yaml: NodePort Service `web-nodeport` (nodePort 30080)
- web-ingress.yaml: Ingress `web-ingress` (host web.local, path / to web-clusterip:80)

## Steps
1. Deployed the app and the ClusterIP Service
2. Tested the ClusterIP from inside the cluster with a temporary busybox pod (`wget -qO- http://web-clusterip`)
3. Added the NodePort Service and tested it with `curl http://192.168.49.3:30080`
4. Enabled the Ingress controller: `minikube addons enable ingress`
5. Created the Ingress rule and tested it with `curl -H "Host: web.local" http://192.168.49.2`
6. Added `192.168.49.2 web.local` to /etc/hosts and opened http://web.local in the browser

## Request flow
Browser (web.local) -> hosts file resolves to 192.168.49.2 -> Ingress controller (nginx pod) reads the Ingress rule -> Service web-clusterip -> one of the web-app pods -> response returns the same way.

- Ingress: routing rules (host and path)
- Ingress controller: the nginx pod that applies those rules as a reverse proxy
- Service: stable address that load-balances across matching pods
- Pod: runs the application

## ClusterIP vs NodePort vs Ingress
| | ClusterIP | NodePort | Ingress |
|---|---|---|---|
| Reachable from | Inside the cluster only | Outside, via node IP and port 30000-32767 | Outside, via hostname and path on port 80/443 |
| Use case | Internal communication | Quick testing | HTTP routing in production |
| Example | web-clusterip | web-nodeport (30080) | web-ingress (web.local) |

## Troubleshooting
The ingress addon timed out on the first attempt because the images were pulled slowly. Fixed by pre-loading the images with `minikube image load` and enabling the addon again.
