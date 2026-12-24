# NestJS + MongoDB on Kubernetes

A dockerized NestJS app with MongoDB, deployed on a multi-node Minikube cluster running on an AWS EC2 instance.

## Architecture
- **Cluster:** 1 control plane + 2 worker nodes
- **App:** Deployment with 3 replicas, exposed internally by a Service
- **Database:** MongoDB Deployment with 1 replica and its own Service
- **Configuration:** non-sensitive values in a ConfigMap
- **Labels and selectors:** connect Deployments, Pods and Services

## Tech Stack

NestJS, MongoDB, Docker, Kubernetes (Minikube), AWS EC2

## Prerequisites

- An EC2 instance (Ubuntu) with Docker, Minikube and kubectl installed

## Getting Started

```bash
git clone https://github.com/moaazmustafa1/docker_k8s_nestjs_app.git
cd docker_k8s_nestjs_app

# Create a 3-node cluster
minikube start --nodes 3

# Deploy all manifests
kubectl apply -f k8s/

# Verify
kubectl get nodes
kubectl get deploy
kubectl get pods
kubectl get svc
```

Docker image: `moaazmustafa/docker_k8s_nestjs_app:v1`

## Accessing the App

```bash
kubectl port-forward --address 0.0.0.0 service/myapp 8082:5000
```

Then open `http://<EC2_PUBLIC_IP>:8082`.

Allow port 8082 in the EC2 Security Group, preferably from your IP only.

## Screenshots

**Cluster nodes**

![Cluster nodes](screenshots/nodes.png)

**Deployments, Pods and port-forward**

![kubectl output](screenshots/kubectl.png)

**App response in the browser**

![App response](screenshots/app.png)


## Troubleshooting

```bash
kubectl get pods
kubectl describe pod <pod-name>   # events
kubectl logs <pod-name>           # application logs
```

## Future Improvements

- Persistent storage for MongoDB (PersistentVolumeClaim)
- Store credentials in Kubernetes Secrets
- Run a production build instead of watch mode
- Expose the app with an Ingress
