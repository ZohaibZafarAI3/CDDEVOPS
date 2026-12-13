# Task 3 - Stateless Guestbook Application

## Objective
Deploy a stateless Guestbook application on Kubernetes and expose it using NGINX Ingress.

## Components
- Guestbook frontend Deployment with 2 replicas
- Redis leader Deployment with 1 replica
- Guestbook ClusterIP Service
- Redis leader Service
- NGINX Ingress Controller
- Guestbook Ingress

## Deployment
Apply application configuration:

kubectl apply -f guestbook.yaml

Apply Ingress configuration:

kubectl apply -f ingress.yaml

## Verification
kubectl get all -n guestbook
kubectl get ingress -n guestbook

## Access
URL: http://guestbook.local:30080

## Result
The Guestbook application was deployed successfully with two frontend replicas and exposed through NGINX Ingress. All application pods are Running.
