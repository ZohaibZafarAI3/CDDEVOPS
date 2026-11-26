# Task 5 - ConfigMaps and Secrets

## Files
- app-config.yaml: ConfigMap `app-config` (APP_ENV, APP_COLOR, welcome.txt)
- app-secret.yaml: Secret `app-secret` (DB_USER, DB_PASSWORD), values are base64-encoded
- config-test-pod.yaml: busybox pod that uses both as environment variables and as volumes

## Steps
1. Created the ConfigMap with `kubectl apply -f app-config.yaml`
2. Created the Secret with `kubectl create secret generic app-secret --from-literal=DB_USER=root --from-literal=DB_PASSWORD=rootpass`
3. Started the test pod: APP_ENV and DB_PASSWORD are injected as environment variables
4. The ConfigMap is mounted at /etc/config and the Secret at /etc/secret (one file per key)
5. Decoded a Secret value with `echo <value> | base64 -d`: base64 is encoding, not encryption

## Update behavior
After the ConfigMap was changed and re-applied:
- Environment variable: unchanged until the pod is recreated
- Mounted file: updated automatically within about a minute

## ConfigMap vs Secret
| | ConfigMap | Secret |
|---|---|---|
| Purpose | Non-sensitive configuration | Sensitive data (passwords, tokens) |
| Storage | Plain text | Base64-encoded, not encrypted by default |
| kubectl describe | Shows values | Hides values, shows sizes only |
| Usage | Env vars, volumes | Env vars, volumes (kept in memory on the node) |
| Access control | Normal RBAC | Tighter RBAC, optional encryption at rest |
