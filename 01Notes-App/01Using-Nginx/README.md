# Kubernetes First Project - Django Notes App

A complete **Django Notes Application deployed on Kubernetes** using:

* Django Backend
* Frontend Application
* Nginx Reverse Proxy
* MySQL Database
* Kubernetes Deployments, Services and Persistent Storage

This project demonstrates how a real-world multi-service application is deployed inside a Kubernetes cluster.

---

# Architecture Overview

```text
                         Browser
                            |
                            |
                            ▼

                  Nginx Service (NodePort)

                            |
                            |
                            ▼

                       Nginx Pod

                            |
              ┌─────────────┴─────────────┐
              ▼                           ▼

       Frontend Service              Backend Service

              |                           |

              ▼                           ▼

     Frontend Deployment          Backend Deployment

              |                           |

        ┌─────┴─────┐              ┌─────┼─────┐
        ▼           ▼              ▼     ▼     ▼

   Frontend-1   Frontend-2     Backend-1 Backend-2 Backend-3


                            |
                            ▼

                    MySQL Service

                            |
                            ▼

                      MySQL Pod

                            |
                            ▼

                         PVC

                            |
                            ▼

                  Persistent Storage
```

---

# Project Structure

```text
Django-Notes-App-Containerize-with-Docker/

│
├── backend/
│
├── mynotes/
│
├── nginx/
│
├── k8s/
│   │
│   ├── namespace.yaml
│   │
│   ├── mysql/
│   │   ├── secret.yaml
│   │   ├── pvc.yaml
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   │
│   ├── backend/
│   │   ├── configmap.yaml
│   │   ├── secret.yaml
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   │
│   ├── frontend/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   │
│   └── nginx/
│       ├── deployment.yaml
│       └── service.yaml
│
└── docker-compose.yml
```

---

# Kubernetes Resources Used

## Namespace

Namespace provides isolation between different applications.

Example:

```text
nginx namespace

 |
 ├── Frontend
 ├── Backend
 ├── MySQL
 └── Nginx
```

---

# Deployment

Deployments manage application Pods.

Example:

Frontend:

```yaml
replicas: 2
```

Creates:

```text
Frontend Pod 1

Frontend Pod 2
```

Backend:

```yaml
replicas: 3
```

Creates:

```text
Backend Pod 1

Backend Pod 2

Backend Pod 3
```

Benefits:

* Scaling
* Self healing
* Rolling updates
* Rollback

---

# Services

Services provide stable networking for Pods.

Pods are temporary, but Services provide a permanent DNS name and IP.

Example:

```text
backend-service

        |
        |
        ▼

Backend Pods
```

Used Services:

* Nginx Service
* Frontend Service
* Backend Service
* MySQL Service

---

# Nginx Reverse Proxy

Nginx works as the entry point of the application.

Flow:

```text
User

↓

Nginx

↓

Frontend

↓

Backend API

↓

MySQL
```

Responsibilities:

* Serve frontend files
* Forward API requests
* Hide internal services

---

# Database Storage

MySQL uses Kubernetes Persistent Storage.

Flow:

```text
MySQL Pod

↓

PVC (PersistentVolumeClaim)

↓

PV (PersistentVolume)

↓

Storage
```

Without PVC:

```text
Pod deleted

↓

Database data lost
```

With PVC:

```text
Pod deleted

↓

New Pod created

↓

Data remains safe
```

---

# Secrets and ConfigMaps

## Secret

Used for sensitive data:

Examples:

```text
Database password

Username

Secret keys
```

---

## ConfigMap

Used for non-sensitive configuration:

Examples:

```text
Environment variables

Application settings
```

---

# Deployment Process

## 1. Clone Repository

```bash
git clone https://github.com/Codewithhammad6/Kubernetes-First-Project-Notes-App.git

cd Kubernetes-First-Project-Notes-App
```

---

## 2. Create Namespace

```bash
kubectl apply -f k8s/namespace.yaml
```

---

## 3. Deploy MySQL

```bash
kubectl apply -f k8s/mysql/
```

Creates:

```text
Secret

PVC

MySQL Deployment

MySQL Service
```

---

## 4. Deploy Backend

```bash
kubectl apply -f k8s/backend/
```

Creates:

```text
ConfigMap

Secret

Backend Deployment

Backend Service
```

---

## 5. Deploy Frontend

```bash
kubectl apply -f k8s/frontend/
```

Creates:

```text
Frontend Deployment

Frontend Service
```

---

## 6. Deploy Nginx

```bash
kubectl apply -f k8s/nginx/
```

Creates:

```text
Nginx Deployment

Nginx Service
```

---

# Check Application

Check all resources:

```bash
kubectl get all -n nginx
```

Check Pods:

```bash
kubectl get pods -n nginx
```

Check Services:

```bash
kubectl get svc -n nginx
```

---

# Access Application

For NodePort Service:

```text
http://NODE-IP:30080
```

Flow:

```text
Browser

↓

NodePort Service

↓

Nginx Pod

↓

Application
```

---

# Kind vs Kubeadm Storage Note

## Kind

Kind is mainly used for learning and testing.

Usually:

```text
PVC
```

is enough for practice.

---

## Kubeadm

Production-style self-managed clusters normally use:

```text
PV

+

PVC
```

Storage examples:

* AWS EBS
* Azure Disk
* Google Persistent Disk
* NFS

---

# Kubernetes Concepts Covered

This project covers:

✅ Namespace
✅ Deployment
✅ ReplicaSet
✅ Pods
✅ Services
✅ NodePort
✅ ConfigMap
✅ Secret
✅ PersistentVolumeClaim
✅ Persistent Storage
✅ Nginx Reverse Proxy
✅ Scaling
✅ Multi-service Application Deployment

---

# Final Architecture Flow

```text
Browser

↓

Nginx Service

↓

Nginx Pod

↓

Frontend Service
        |
        ▼
Frontend Pods


Backend Service
        |
        ▼
Backend Pods


MySQL Service
        |
        ▼
MySQL Pod

        |
        ▼

Persistent Storage
```

---

# Learning Goal

The purpose of this project is to understand how a real production-style application is deployed on Kubernetes with multiple services, networking, configuration management and persistent database storage.
