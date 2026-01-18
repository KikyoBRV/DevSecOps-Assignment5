# DevSecOps Assignment-05: K8s - Deployment, Service, ConfigMap, Secret

This repository contains Kubernetes manifests to deploy:
- A demo web application: `nanajanashia/k8s-demo-app:v1.0`
- A MongoDB database: `mongo:5.0`

The deployment uses Kubernetes components required by the assignment:
- Deployments
- Services
- ConfigMap
- Secret (NOT committed publicly)

Target platform: **Azure Kubernetes Service (AKS)**  
Cluster access tool: **kubectl**

## Repository Files

Included in this repo:
- `mongo-config.yaml` — ConfigMap for MongoDB endpoint
- `mongo.yaml` — MongoDB Deployment + Service (ClusterIP)
- `webapp.yaml` — WebApp Deployment + Service (LoadBalancer)

Not included in this repo (by requirement):
- `mongo-secret.yaml` — Kubernetes Secret holding MongoDB username/password (do not share publicly)

## Prerequisites

- An existing AKS cluster
- Azure CLI installed and logged in
- kubectl installed

## Connect kubectl to AKS

1. Login to Azure:
```
az login
```
2. Get AKS credential (updates kubeconfig):
```
az aks get-credentials --resource-group <RESOURCE_GROUP> --name <AKS_CLUSTER_NAME> --overwrite-existing
```
3. Verify connection:
```
kubectl get nodes
```
4. Deploy to AKS by Apply manifests in this order
```
kubectl apply -f mongo-config.yaml
kubectl apply -f mongo-secret.yaml
kubectl apply -f mongo.yaml
kubectl apply -f webapp.yaml
```
5. Verification Commands
```
kubectl get all
kubectl get pod
kubectl get configmap
kubectl get secret
kubectl describe service webapp-service
kubectl describe pod <pod-name>
```
6. Access the Application from a Browser
```
http://<EXTERNAL-IP>:3000
```