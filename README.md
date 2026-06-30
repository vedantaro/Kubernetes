# Kubernetes (K8S) Learning

A beginner-friendly guide to learning Kubernetes from scratch.

## What is Kubernetes?

Kubernetes (K8S) is a tool that helps you **run, manage, and scale** your containers (like Docker containers) automatically. Think of it as a manager that makes sure your apps are always running and healthy.

## Folder Structure

```
2 - K8S/
├── README.md                  # You are here
├── K8S_Commands.txt           # Cheatsheet of common kubectl commands
└── 1 - Pods/
    └── 1_Pod_Creation.yaml    # Basic Pod creation example
```

## Key Concepts (Simple English)

| Concept | What It Is |
|---------|-----------|
| **Cluster** | A group of machines (nodes) working together |
| **Node** | A single machine in the cluster (can be physical or virtual) |
| **Pod** | The smallest unit — a wrapper around one or more containers |
| **Container** | Your actual app running inside a Pod (e.g., nginx, node.js) |
| **Deployment** | Manages Pods for you — handles scaling, updates, and restarts |
| **Service** | A stable way to access your Pods (gives them a fixed address) |
| **Namespace** | A way to organize and separate resources (like folders) |
| **Label** | A tag you put on resources to group/filter them |
| **YAML file** | The config file where you define what you want K8s to create |

## How to Use

1. **Start your cluster** (using Minikube, Kind, or a cloud provider)
2. **Write a YAML file** describing what you want (Pod, Deployment, etc.)
3. **Apply it** using `kubectl apply -f <your-file.yaml>`
4. **Check status** using `kubectl get pods` or `kubectl get all`

## Quick Start Example

```bash
# Create the pod from the YAML file
kubectl apply -f "1 - Pods/1_Pod_Creation.yaml"

# Check if it's running
kubectl get pods

# Get details about it
kubectl describe pod learning

# Delete it when done
kubectl delete -f "1 - Pods/1_Pod_Creation.yaml"
```

## Learning Path

- [x] Pods — Creating and managing basic Pods
- [x] ReplicaSets — Running multiple copies of a Pod
- [x] Deployments — Managing updates and rollbacks
- [x] Services — Exposing Pods to the network (ClusterIP, NodePort, LoadBalancer)
- [x] ConfigMaps & Secrets — Managing configuration
- [x] Namespaces — Organizing resources
- [ ] Volumes — Persistent storage (skip for now — only needed for databases inside K8s)
