## Kubernetes Deployment using Minikube
Deploy Flask Backend and Express Frontend in Kubernetes (Minikube)

## 1. Introduction
This project demonstrates deployment of a Flask backend and Express frontend application into a local Kubernetes cluster using Minikube. The frontend communicates with the backend service inside the cluster.

## 2. Prerequisites
- Docker installed
- Minikube installed
- kubectl installed
- Git installed

![Versions](./images/image.png)

## 3. Steps to Deploy in Minikube
Step 1: Start Minikube
```bash
minikube start
```
![minikubestart](./images/image-1.png)

Step 2: Configure Docker Environment
```bash
eval $(minikube docker-env)
```
Step 3: Build Docker Images
```bash
docker build -t flask-app ./flask-backend
docker build -t express-app ./express-frontend
```
![backendDocker](./images/image-2.png)
![backendDocker](./images/image-3.png)

![Frontend Docker](./images/image-4.png)
![FrontEndDocker](./images/image-5.png)

Step 4: Apply Kubernetes Configurations
```bash
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/frontend-deployment.yaml
```
![deploymentflask](./images/image-6.png)
![deploymentback](./images/image-7.png)

Step 5: Verify Deployments
```bash
kubectl get pods
kubectl get services
```
![ApplyKubernetes](./images/image-9.png)
![serviceCheck](./images/image-10.png)

Step 6: Access Application
minikube service frontend-service


![alt text](./images/image-11.png)
