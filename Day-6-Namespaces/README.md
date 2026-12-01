# Day 6 – Kubernetes Namespaces

## Overview

This hands-on lab demonstrates Kubernetes Namespaces and
how they provide logical separation of resources within
a single Kubernetes cluster.

We will create development and production namespaces
and deploy the same Nginx application independently
in both environments.

## 1. What is a Namespace?

A Namespace is a Kubernetes resource used to logically
organize and separate resources within a Kubernetes cluster.

### Key Features

- Logical resource separation
- Environment management
- Resource organization
- Support for multiple teams
- Resource quota management
- Namespace-level access control

## 2. Default Kubernetes Namespaces

| Namespace | Purpose |
|-----------|---------|
| default | Default namespace for application resources |
| kube-system | Kubernetes system components |
| kube-public | Publicly readable cluster information |
| kube-node-lease | Node heartbeat and availability tracking |

## 3. Prerequisites

- Running Kubernetes or Amazon EKS cluster
- kubectl configured
- Active worker nodes

## 4. Directory Structure

```text
Day-7-Kubernetes-Namespaces/
├── namespace.yml
├── deployment.yml
├── service.yml
└── README.md
```

## 5. Create Namespaces

### Method 1: Using kubectl

```bash
kubectl create namespace dev
kubectl create namespace prod
```

### Method 2: Using YAML

```bash
kubectl apply -f namespace.yml
```

Use either method to create the namespaces.

### Verify Namespaces

```bash
kubectl get namespaces
```

Short command:

```bash
kubectl get ns
```

## 6. Deploy Application in Dev Namespace

Deploy the Nginx application and Service inside the
development namespace.

```bash
kubectl apply -f deployment.yml -n dev
kubectl apply -f service.yml -n dev
```

Verify resources:

```bash
kubectl get deployments -n dev
kubectl get pods -n dev
kubectl get svc -n dev
```

## 7. Deploy Application in Prod Namespace

Deploy the same application inside the production namespace.

```bash
kubectl apply -f deployment.yml -n prod
kubectl apply -f service.yml -n prod
```

Verify resources:

```bash
kubectl get deployments -n prod
kubectl get pods -n prod
kubectl get svc -n prod
```

The same Deployment and Service names can exist in
different namespaces without naming conflicts.

## 8. Access the Applications

Retrieve the Load Balancer DNS names for both environments.

### Development Environment

```bash
kubectl get svc -n dev
```

### Production Environment

```bash
kubectl get svc -n prod
```

Copy the DNS name displayed under EXTERNAL-IP and
open it in a browser to access the Nginx application.

Each namespace has its own Deployment, Pods, Service
and associated AWS Load Balancer.

## 9. View Resources Across Namespaces

View common application resources in the dev namespace:

```bash
kubectl get all -n dev
```

View common application resources in the prod namespace:

```bash
kubectl get all -n prod
```

View Pods across all namespaces:

```bash
kubectl get pods -A
```

View Services across all namespaces:

```bash
kubectl get svc -A
```

View common application resources across all namespaces:

```bash
kubectl get all -A
```

Note: kubectl get all does not display every Kubernetes
resource type.

## 10. Change the Default Working Namespace

By default, kubectl uses the namespace configured
in the current context.

Switch to the dev namespace:

```bash
kubectl config set-context --current --namespace=dev
```

Now execute commands without specifying the namespace:

```bash
kubectl get pods
kubectl get svc
```

Switch to the prod namespace:

```bash
kubectl config set-context --current --namespace=prod
```

Switch back to the default namespace:

```bash
kubectl config set-context --current --namespace=default
```

Check the currently configured namespace:

```bash
kubectl config view --minify
```

## 11. Namespaced vs Cluster-Scoped Resources

| Namespaced Resources | Cluster-Scoped Resources |
|----------------------|--------------------------|
| Pods | Nodes |
| Deployments | Namespaces |
| ReplicaSets | PersistentVolumes |
| Services | StorageClasses |
| ConfigMaps | ClusterRoles |
| Secrets | ClusterRoleBindings |
| PersistentVolumeClaims | CustomResourceDefinitions |

List namespaced resource types:

```bash
kubectl api-resources --namespaced=true
```

List cluster-scoped resource types:

```bash
kubectl api-resources --namespaced=false
```

## 12. Lab Architecture

```text
Kubernetes Cluster
│
├── dev
│   ├── nginx-deployment
│   │   ├── Pod 1
│   │   └── Pod 2
│   └── nginx-service (LoadBalancer)
│
├── prod
│   ├── nginx-deployment
│   │   ├── Pod 1
│   │   └── Pod 2
│   └── nginx-service (LoadBalancer)
│
├── default
├── kube-system
├── kube-public
└── kube-node-lease
```

## 13. Clean Up Resources

Delete the Services first to initiate the removal
of the associated AWS Load Balancers.

```bash
kubectl delete -f service.yml -n dev
kubectl delete -f service.yml -n prod
```

Delete both namespaces:

```bash
kubectl delete -f namespace.yml
```

Alternatively:

```bash
kubectl delete namespace dev
kubectl delete namespace prod
```

Deleting a namespace also deletes the namespaced
resources inside it.

Verify:

```bash
kubectl get ns
kubectl get pods -A
```

## Important Notes

- Resource names must be unique within the same namespace.
- Identical resource names can exist in different namespaces.
- Namespaces provide logical separation, not automatic network isolation.
- Network Policies can be used to control network communication.
- ResourceQuota can be used to restrict namespace resource consumption.
- RBAC can be used to configure namespace-level access permissions.
- Nodes and PersistentVolumes are cluster-scoped resources.
- The -n flag specifies a particular namespace.
- The -A flag displays resources across all namespaces.
- Multiple LoadBalancer Services may incur additional AWS charges.
- Deleting a namespace deletes its associated namespaced resources.

## Learning Outcomes

- Understanding Kubernetes Namespaces
- Understanding default Kubernetes namespaces
- Creating namespaces using CLI and YAML
- Deploying applications in different namespaces
- Managing development and production environments
- Reusing Kubernetes manifests across namespaces
- Understanding namespaced and cluster-scoped resources
- Switching the default working namespace
- Managing and deleting namespace resources

## Conclusion

Kubernetes Namespaces provide a mechanism to logically
organize and separate resources within a single cluster.

They simplify resource management, environment separation
and access control, making Kubernetes suitable for managing
multiple applications and teams within shared infrastructure.

---

## Author

**Shoaib Ali Bhat**  
Cloud & DevOps Engineer

This repository is part of my hands-on Kubernetes and DevOps
learning journey, focused on implementing real-world cloud
infrastructure, automation, and container orchestration.