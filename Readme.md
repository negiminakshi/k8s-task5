# 🚀 **Kubernetes Nginx Deployment using Minikube**

## 🧠 **Overview**
This project deploys an **Nginx web server** on a **Kubernetes cluster** running in **Minikube**.

---

## ⚙️ **Deployment Steps**

### 🔹 Run all commands at once:
```bash
minikube start --driver=docker
kubectl create namespace nginx
kubectl apply -f deployment.yml
kubectl apply -f service.yml
kubectl get pods -n nginx
kubectl get svc -n nginx
minikube service nginx-service -n nginx --url


## Outcome

Deployed Nginx on Minikube

Verified Pods and Services

Accessed app through NodePort

Practiced scaling and managing deployments
