# Kubernetes Flask + Redis Application Deployment

A simple hands-on project to deploy a **Flask web application with Redis on Kubernetes**.

This project covers Docker image building, Kubernetes Deployments and Services, NodePort access, and troubleshooting local container images with **containerd (`ctr`)**.

---

## 📌 Objective

The objective of this project is to deploy a Flask web application with Redis on a Kubernetes cluster and understand how the application components communicate with each other.

### Key Objectives

* Build a Flask application Docker image.
* Deploy Flask and Redis using Kubernetes.
* Create Kubernetes Services for application communication.
* Expose the Flask application using NodePort.
* Understand Kubernetes Pod and Service communication.
* Troubleshoot `ErrImageNeverPull`.
* Understand how Kubernetes uses containerd.
* Import a local Docker image into containerd using `ctr`.
* Verify the complete application flow.

---

## 🏗️ Architecture

```text
                    Kubernetes Cluster
┌──────────────────────────────────────────────────┐
│                                                  │
│              ┌─────────────────┐                 │
│              │  Flask Service  │                 │
│              │    NodePort     │                 │
│              │     :30007      │                 │
│              └────────┬────────┘                 │
│                       │                          │
│                       ▼                          │
│              ┌─────────────────┐                 │
│              │    Flask Pod    │                 │
│              │   Port :5000    │                 │
│              └────────┬────────┘                 │
│                       │                          │
│                       │ Redis connection         │
│                       ▼                          │
│              ┌─────────────────┐                 │
│              │  Redis Service  │                 │
│              │    ClusterIP    │                 │
│              └────────┬────────┘                 │
│                       │                          │
│                       ▼                          │
│              ┌─────────────────┐                 │
│              │    Redis Pod    │                 │
│              │   Port :6379    │                 │
│              └─────────────────┘                 │
│                                                  │
└──────────────────────┬───────────────────────────┘
                       │
                       ▼
                User / Client
              node01:30007
```

### Application Flow

```text
User
  │
  ▼
Flask NodePort Service
  │
  ▼
Flask Pod
  │
  ▼
Redis Service
  │
  ▼
Redis Pod
```

---

## 🛠️ Technologies Used

| Technology | Purpose                         |
| ---------- | ------------------------------- |
| Docker     | Build the Flask container image |
| Kubernetes | Container orchestration         |
| Flask      | Web application                 |
| Redis      | Application data store          |
| containerd | Container runtime               |
| `ctr`      | CLI for containerd              |
| kubectl    | Kubernetes command-line tool    |
| Linux      | Operating environment           |

---

# 🚀 Deployment Steps

## 1. Clone the Repository

Clone the project:

```bash
git clone https://github.com/Gitesh7099/k8s-flask-redis.git
```

Move into the project:

```bash
cd k8s-flask-redis/k8s-flask-redis
```

---

## 2. Check the Flask Application

Inspect the Dockerfile:

```bash
cat flask-app/Dockerfile
```

Check the Flask application:

```bash
cat flask-app/app.py
```

These files help us understand how the Flask application is packaged and how it communicates with Redis.

---

## 3. Build the Docker Image

Move into the Flask application directory:

```bash
cd flask-app
```

Build the image:

```bash
docker build -t flask-redis-app:v2 .
```

Verify the image:

```bash
docker images | grep flask-redis-app
```

Expected image:

```text
flask-redis-app:v2
```

---

## 4. Move to Kubernetes Manifests

Move to the Kubernetes directory:

```bash
cd ../k8s
```

The directory contains Kubernetes manifests for Flask and Redis.

```text
k8s/
├── redis-deployment.yaml
├── redis-service.yaml
├── flask-deployment.yaml
└── flask-service.yaml
```

---

# 5. Deploy Redis

Create the Redis Deployment:

```bash
kubectl apply -f redis-deployment.yaml
```

Create the Redis Service:

```bash
kubectl apply -f redis-service.yaml
```

Check the Redis Pod:

```bash
kubectl get pods
```

---

# 6. Deploy Flask

Create the Flask Deployment:

```bash
kubectl apply -f flask-deployment.yaml
```

Create the Flask Service:

```bash
kubectl apply -f flask-service.yaml
```

Check the Pods:

```bash
kubectl get pods -o wide
```

---

# ⚠️ 7. Troubleshooting `ErrImageNeverPull`

If the Flask Pod shows:

```text
ErrImageNeverPull
```

Kubernetes cannot find the required image:

```text
flask-redis-app:v2
```

This commonly happens when the image was built locally on the control-plane node but the Flask Pod is scheduled on another Kubernetes node.

### Check where the Pod is running

```bash
kubectl get pods -o wide
```

If the Flask Pod is running on `node01`, the image must also be available in the container runtime on `node01`.

---

## 8. Save the Docker Image

Save the Docker image as a tar file:

```bash
docker save flask-redis-app:v2 -o /tmp/flask-redis-app-v2.tar
```

---

## 9. Copy the Image to `node01`

Copy the image:

```bash
scp /tmp/flask-redis-app-v2.tar node01:/tmp/
```

Connect to the node:

```bash
ssh node01
```

---

## 10. Import the Image into containerd

Import the image into the Kubernetes containerd namespace:

```bash
ctr -n k8s.io images import /tmp/flask-redis-app-v2.tar
```

Verify the image:

```bash
ctr -n k8s.io images ls | grep flask-redis-app
```

Expected result should contain:

```text
flask-redis-app:v2
```

Exit the node:

```bash
exit
```

### Why `ctr`?

Kubernetes commonly uses **containerd** as its container runtime.

The image flow is:

```text
Docker
   │
   │ docker save
   ▼
.tar image
   │
   │ scp
   ▼
node01
   │
   │ ctr import
   ▼
containerd
   │
   ▼
Kubernetes
```

---

# 11. Restart Flask Pods

After importing the image, delete the existing Flask Pods:

```bash
kubectl delete pods -l app=flask
```

The Kubernetes Deployment automatically creates replacement Pods.

Check the Pods:

```bash
kubectl get pods
```

Wait until the Flask Pod becomes:

```text
READY   1/1
STATUS  Running
```

---

# 12. Verify Kubernetes Resources

### Check Pods

```bash
kubectl get pods
```

### Check Services

```bash
kubectl get svc
```

### Check Flask Endpoints

```bash
kubectl get endpoints flask-service
```

### Check Redis Endpoints

```bash
kubectl get endpoints redis
```

Endpoints help confirm that the Services are connected to the correct Pods.

---

# 13. Test the Application

Access the Flask application through the NodePort:

```bash
curl http://node01:30007/
```

If the deployment is working correctly, the Flask application should return its response.

---

# 🔍 Troubleshooting Commands

If something doesn't work, start with these commands.

### Check Pods

```bash
kubectl get pods -o wide
```

### Describe a Pod

```bash
kubectl describe pod <pod-name>
```

### Check Pod Logs

```bash
kubectl logs <pod-name>
```

### Check Services

```bash
kubectl get svc
```

### Check Endpoints

```bash
kubectl get endpoints
```

### Check Kubernetes Events

```bash
kubectl get events --sort-by=.lastTimestamp
```

---

# 🧠 Important Concepts

## Kubernetes Deployment

A Deployment manages Pods and makes sure the desired number of application instances are running.

```text
Deployment
     │
     ▼
   Pod
```

## Kubernetes Service

A Service provides a stable network endpoint for Pods.

```text
Service
   │
   ▼
Pod
```

## NodePort

NodePort exposes a Kubernetes Service on a port available on the Kubernetes nodes.

In this project:

```text
NodePort = 30007
```

Application access:

```text
http://node01:30007/
```

## Redis

Redis is used by the Flask application as a backend data store.

```text
Flask
  │
  ▼
Redis Service
  │
  ▼
Redis Pod
```

## containerd

`containerd` is a container runtime used by Kubernetes to manage container images and containers.

`ctr` is the command-line tool that can communicate directly with containerd.

---

# 📋 Complete Command Reference

```bash
# Clone
git clone https://github.com/solomanantony/k8s-flask-redis
cd k8s-flask-redis/k8s-flask-redis

# Check application
cat flask-app/Dockerfile
cat flask-app/app.py

# Build image
cd flask-app
docker build -t flask-redis-app:v2 .

# Kubernetes manifests
cd ../k8s

# Deploy Redis
kubectl apply -f redis-deployment.yaml
kubectl apply -f redis-service.yaml

# Deploy Flask
kubectl apply -f flask-deployment.yaml
kubectl apply -f flask-service.yaml

# Check Pods
kubectl get pods -o wide

# If ErrImageNeverPull
docker save flask-redis-app:v2 -o /tmp/flask-redis-app-v2.tar
scp /tmp/flask-redis-app-v2.tar node01:/tmp/

ssh node01

ctr -n k8s.io images import /tmp/flask-redis-app-v2.tar
ctr -n k8s.io images ls | grep flask-redis-app

exit

# Restart Flask
kubectl delete pods -l app=flask

# Verify
kubectl get pods
kubectl get svc
kubectl get endpoints flask-service
kubectl get endpoints redis

# Test
curl http://node01:30007/
```

---

# 🎯 What I Learned

Through this project, I practiced:

* Building container images using Docker
* Deploying applications using Kubernetes
* Creating Kubernetes Deployments
* Creating ClusterIP and NodePort Services
* Connecting Flask with Redis
* Understanding Pod-to-Service communication
* Troubleshooting `ErrImageNeverPull`
* Transferring container images between Kubernetes nodes
* Working with containerd and `ctr`
* Verifying Kubernetes networking using Services and Endpoints

---

# 📁 Project Structure

```text
k8s-flask-redis/
│
└── k8s-flask-redis/
    │
    ├── flask-app/
    │   ├── Dockerfile
    │   └── app.py
    │
    └── k8s/
        ├── flask-deployment.yaml
        ├── flask-service.yaml
        ├── redis-deployment.yaml
        └── redis-service.yaml
```

---

## ⭐ Key Takeaway

This project demonstrates a basic but important Kubernetes workflow:

```text
Build Image
     ↓
Deploy Application
     ↓
Create Services
     ↓
Connect Flask → Redis
     ↓
Troubleshoot Image Availability
     ↓
Verify Services & Endpoints
     ↓
Test Application
```

It is a practical example of how **Docker, Kubernetes, Flask, Redis, containerd, and `ctr` work together in a containerized environment.**
