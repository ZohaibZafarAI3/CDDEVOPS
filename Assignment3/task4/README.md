# Task 4 - Applications (MySQL, phpMyAdmin, PV and PVC)

## Files
- mysql-pv.yaml: PersistentVolume (1Gi, hostPath /mnt/data/mysql, class manual, Retain)
- mysql-pvc.yaml: PersistentVolumeClaim (1Gi, ReadWriteOnce, class manual)
- mysql-statefulset.yaml: headless Service `mysql` and StatefulSet `mysql` (mysql:8.0), pinned to the node labeled disktype=ssd
- phpmyadmin.yaml: Deployment and NodePort Service for phpMyAdmin (PMA_HOST=mysql)
- pv-pvc-architecture.drawio and pv-pvc.drawio.png: architecture diagram

## Steps
1. Created the PV and PVC: both showed Bound
2. Deployed MySQL as a StatefulSet with the PVC mounted at /var/lib/mysql
3. Deployed phpMyAdmin as a Deployment exposed with NodePort
4. Inserted sample data (database `school`, table `students`)
5. Deleted pod mysql-0: the StatefulSet recreated it and the data was still there
6. Opened phpMyAdmin in the browser and logged in as root

## PV-PVC architecture
Pod mysql-0 -> volume mysql-storage -> PVC mysql-pvc -> PV mysql-pv -> hostPath /mnt/data/mysql on minikube-m02.
- PV: a piece of storage in the cluster
- PVC: a pod's request for storage; Kubernetes binds it to a PV with a matching size, access mode and storage class
- The data lives outside the container, so deleting the pod does not delete it
- Limitation: hostPath ties the data to one node, so a nodeSelector is used

## Troubleshooting
- Slow image pulls: fixed with `minikube image load`
- Pod stuck in Terminating: fixed with `kubectl delete pod --force --grace-period=0`
- MySQL crashed with "data directory has files in it": cleared the hostPath folder on the node and recreated the pod
