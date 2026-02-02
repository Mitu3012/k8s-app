# Kubernetes Web App Deployment (Local)

This project demonstrates how to deploy a **Dockerized web application** on a **local Kubernetes cluster** using **Minikube**.  
It covers core Kubernetes concepts such as **Deployments, Services, scaling, rolling updates**, and common issue troubleshooting like `ImagePullBackOff`.

---

## Tech Stack
- Linux
- Docker
- Kubernetes
- Minikube
- kubectl
- Nginx

---

##  Project Structure

k8s-webapp/
├── app/
│ ├── Dockerfile
│ └── index.html
├── k8s/
│ ├── deployment.yaml
│ ├── service.yaml
│ └── configmap.yaml
└── README.md


---

## What This Project Does
- Builds a Docker image for a simple web app
- Runs the app on a local Kubernetes cluster
- Exposes the app using a Kubernetes Service
- Scales pods horizontally
- Performs rolling updates with zero downtime
- Demonstrates how to fix `ImagePullBackOff` errors

---

##  Prerequisites
Make sure the following are installed:
- Docker
- Minikube
- kubectl

Verify:
bash
docker --version
minikube version
kubectl version --client

## Setup & Run
Start Minikube

minikube start

##Use Minikube Docker Daemon

eval $(minikube docker-env)

##Build Docker Image

docker build -t k8s-webapp:v1 app/

Verify:

docker images | grep k8s-webapp

## Deploy to Kubernetes
Apply Deployment

kubectl apply -f k8s/deployment.yaml

## Apply Service

kubectl apply -f k8s/service.yaml

## Check status:

kubectl get pods
kubectl get services

## Access the Application

minikube service webapp-service

The app will open in your browser.
## Scaling the Application

kubectl scale deployment webapp-deployment --replicas=5
kubectl get pods

## Rolling Update

Update the app and rebuild the image:

docker build -t k8s-webapp:v2 app/

## Update deployment:

kubectl set image deployment/webapp-deployment webapp=k8s-webapp:v2

## Check rollout:

kubectl rollout status deployment webapp-deployment

## Rollback if needed:

kubectl rollout undo deployment webapp-deployment

### Common Issue: ImagePullBackOff
Cause

Kubernetes cannot pull the image because:

    Image is only available locally

    Wrong image name or tag

    Kubernetes tries to pull from Docker Hub

Fix (Minikube)

eval $(minikube docker-env)
docker build -t k8s-webapp:v1 .

Or:

minikube image load k8s-webapp:v1

Also ensure:

imagePullPolicy: IfNotPresent

