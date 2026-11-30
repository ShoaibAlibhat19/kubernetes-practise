# Day 2 – Kubernetes Workloads
## Overview

This hands-on lab demonstrates the fundamentals of Kubernetes workloads using Pods, ReplicaSets, and Deployments. It also covers self-healing, scaling, deployment strategies, rolling updates, and rollbacks.

## Repository Structure

```text
Day-2-Kubernetes-Workloads/
├── pod.yml
├── replicaset.yml
├── deployment.yml
└── README.md
```

## Prerequisites

- Running Kubernetes cluster
- kubectl installed and configured
- Basic understanding of Kubernetes architecture

## 1. Pod

A Pod is the smallest deployable unit in Kubernetes. It contains one or more containers that share networking and storage resources.

### Create a Pod

```bash
kubectl apply -f pod.yml
```

### Verify the Pod

```bash
kubectl get pods
kubectl get pods -o wide
kubectl get pods --show-labels
kubectl describe pod web-server-pod
```

### Access the Container

```bash
kubectl exec -it web-server-pod -- /bin/bash
```

### Check Logs

```bash
kubectl logs web-server-pod
```

### Delete the Pod

```bash
kubectl delete -f pod.yml
```
**Limitation:** A standalone Pod does not provide replica management or automatic recreation if deleted.
To overcome these limitations, we use ReplicaSet, which provides scaling and Pod-level self-healing.

## 2. ReplicaSet

A ReplicaSet ensures that the desired number of Pod replicas
are running at all times.

### Create a ReplicaSet

```bash
kubectl apply -f replicaset.yml
```

### Verify Resources

```bash
kubectl get rs
kubectl get pods
kubectl describe rs web-server-replicaset
```

### Test Self-Healing

```bash
kubectl delete pod <pod-name>
kubectl get pods -w
```

The ReplicaSet automatically creates a replacement Pod
to maintain the desired replica count.

### Scale the ReplicaSet

```bash
kubectl scale rs web-server-replicaset --replicas=5
kubectl get pods
```

### Delete the ReplicaSet

```bash
kubectl delete -f replicaset.yml
```
**Limitation:** ReplicaSet does not automatically update existing Pods when the container image changes and does not support rolling updates or rollbacks.
To overcome these limitations, we use Deployment, which provides controlled application updates and version management.

## 3. Deployment

A Deployment manages ReplicaSets and provides declarative
application updates, scaling, self-healing, and rollbacks.

### Create a Deployment

```bash
kubectl apply -f deployment.yml
```

### Verify Resources

```bash
kubectl get deployments
kubectl get rs
kubectl get pods
kubectl describe deployment prod-server-deployment
```

### Scale the Deployment

```bash
kubectl scale deployment prod-server-deployment --replicas=5
kubectl get pods
```

## 4. Deployment Strategies

Kubernetes supports two Deployment strategies.

### A. RollingUpdate Strategy

Gradually replaces old Pods with new Pods while maintaining
application availability.

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

- maxSurge: Allows one additional Pod during an update.
- maxUnavailable: Ensures no desired replicas become unavailable
  due to the rolling update.
- Designed to minimize application downtime.

### Default Deployment Strategy

If no strategy is specified, Kubernetes uses RollingUpdate
with the following default values:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 25%
    maxUnavailable: 25%
```

### B. Recreate Strategy

Terminates all old Pods before creating new Pods.

```yaml
strategy:
  type: Recreate
```

This strategy causes application downtime during updates.

## 5. Perform a Rolling Update

Update the Nginx container image:

```bash
kubectl set image deployment/prod-server-deployment nginx-container=nginx:1.26
```

### Monitor the Update

```bash
kubectl rollout status deployment/prod-server-deployment
kubectl get pods -w
```

### Verify the Updated Image

```bash
kubectl describe deployment prod-server-deployment
```

## 6. Rollout History and Rollback

### Check Rollout History

```bash
kubectl rollout history deployment/prod-server-deployment
```

### Rollback to the Previous Version

```bash
kubectl rollout undo deployment/prod-server-deployment
```

### Rollback to a Specific Revision

```bash
kubectl rollout undo deployment/prod-server-deployment --to-revision=1
```

### Restart a Deployment

```bash
kubectl rollout restart deployment/prod-server-deployment
```
### Why Deployment?
It provides all the features of ReplicaSet, including scaling and self-healing, along with RollingUpdate, Recreate strategy, rollout history, and rollbacks.
It enables controlled application updates with minimal or no downtime when configured correctly, making it the preferred choice for stateless applications.

## 7. Pod vs ReplicaSet vs Deployment

| Feature | Pod | ReplicaSet | Deployment |
|---------|-----|------------|------------|
| Runs Containers | Yes | Yes | Yes |
| Replica Management | No | Yes | Yes |
| Pod Self-Healing | No | Yes | Yes |
| Scaling | No | Yes | Yes |
| Rolling Updates | No | No | Yes |
| Recreate Strategy | No | No | Yes |
| Rollback | No | No | Yes |

## 8. Kubernetes Workload Hierarchy

```text
Deployment
    └── ReplicaSet
          ├── Pod 1
          ├── Pod 2
          └── Pod 3
```

A Deployment manages ReplicaSets, and ReplicaSets manage Pods.

## 9. Cleanup

```bash
kubectl delete -f deployment.yml
kubectl get all
```
## Author

**Shoaib Ali Bhat**  
Cloud & DevOps Engineer
