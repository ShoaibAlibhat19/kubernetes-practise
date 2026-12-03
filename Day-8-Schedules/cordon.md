# Kubernetes Scheduling – Cordon and Uncordon

## Overview

This hands-on lab demonstrates how to control Pod scheduling on Kubernetes worker nodes using Cordon and Uncordon.

## 1. Cordon

Cordon marks a worker node as unschedulable, preventing the Kubernetes Scheduler from scheduling new application Pods on that node.

- Existing Pods continue running.
- New Pods are scheduled on other available nodes.
- The worker node remains active.
- Cordon has no effect on existing running Pods.

## 2. Uncordon

Uncordon makes a worker node schedulable again, allowing the Kubernetes Scheduler to schedule new Pods on that node.

## 3. Hands-on Practice

### Check Available Worker Nodes

```bash
kubectl get nodes
```

Ensure both worker nodes are available for scheduling.

### Apply the Deployment

The Deployment is configured with 3 replicas.

```bash
kubectl apply -f deployment.yaml
```

### Check Pod Distribution

```bash
kubectl get pods -o wide
```

Observe how the Pods are distributed across the available worker nodes.

### Cordon One Worker Node

```bash
kubectl cordon <node-name>
```

### Verify Node Status

```bash
kubectl get nodes
```

Expected status:

```text
Ready,SchedulingDisabled
```

### Scale the Deployment to 6 Replicas

```bash
kubectl scale deployment <deployment-name> --replicas=6
```

### Verify Pod Distribution

```bash
kubectl get pods -o wide
```

**Observation:**

- Existing Pods on the cordoned node continue running.
- Newly created Pods are scheduled on the other available worker node, provided sufficient resources are available.
- Cordon has no effect on Pods already running on the node.
- Cordon only prevents normal scheduling of new Pods.

### Uncordon the Worker Node Again

```bash
kubectl uncordon <node-name>
```

### Verify Node Status

```bash
kubectl get nodes
```

Expected status:

```text
Ready
```

### Scale the Deployment to 8 Replicas

```bash
kubectl scale deployment <deployment-name> --replicas=8
```

### Verify Pod Distribution

```bash
kubectl get pods -o wide
```

**Observation:**

- Both worker nodes are now available for scheduling.
- Newly created Pods can be scheduled on either worker node.
- Uncordon does not automatically redistribute existing Pods.
- Equal Pod distribution is not guaranteed.

## 4. Cordon vs Uncordon

| Feature | Cordon | Uncordon |
|---|---|---|
| Normal scheduling | Disabled | Enabled |
| Existing running Pods | Unaffected | Unaffected |
| New application Pods | Not allowed by the scheduler | Allowed |
| Pod eviction | No | No |
| Node status | Ready,SchedulingDisabled | Ready |

## 5. Important Points

- Cordon does not terminate, restart or evict existing Pods.
- Cordon does not shut down the worker node.
- DaemonSet Pods can still be scheduled on cordoned nodes.
- Uncordon enables scheduling again.
- Cordon is commonly used during node maintenance, troubleshooting and upgrades.

## Conclusion

In this lab, we demonstrated how Cordon prevents new application Pods from being scheduled on a specific worker node without affecting existing running Pods, and how Uncordon makes the node available for scheduling again.

## Author

**Shoaib Ali Bhat**
Cloud & DevOps Engineer