# Day 1 – Kubernetes Installation and Cluster Setup

## Overview

This hands-on lab demonstrates Kubernetes fundamentals,
Kubernetes architecture, installation of required tools,
and the creation of an Amazon EKS cluster using eksctl.

## 1. Introduction to Kubernetes

Kubernetes (K8s) is an open-source container orchestration
platform used to automate the deployment, management,
scaling, and self-healing of containerized applications.

### Key Features
- Container orchestration
- Automated deployment
- Scaling
- Self-healing
- Load balancing
- Rolling updates and rollbacks

## 2. Kubernetes Architecture

### Control Plane (Master Node)

The Control Plane manages the Kubernetes cluster and
maintains the desired state of applications.

Components:

- API Server
- etcd
- Scheduler
- Controller Manager
- Cloud Controller Manager

### Worker Node

Worker Nodes are responsible for running containerized
applications inside Pods.

Components:

- Kubelet
- Kube-proxy
- Container Runtime

## 3. Amazon Elastic Kubernetes Service (EKS)

Amazon EKS is a managed Kubernetes service provided by AWS.
AWS manages the Kubernetes Control Plane, reducing the
operational overhead of managing Kubernetes infrastructure.

## 4. Install kubectl

kubectl is a command-line tool used to communicate with
the Kubernetes API Server and manage Kubernetes resources.

### Download kubectl

```bash
curl -LO https://dl.k8s.io/release/v1.35.0/bin/linux/amd64/kubectl
```

### Provide Execution Permission

```bash
chmod +x ./kubectl
```

### Move kubectl to the System Path

```bash
sudo mv ./kubectl /usr/local/bin/kubectl
```

### Verify Installation

```bash
kubectl version --client
```

### Complete kubectl Installation Commands

```bash
curl -LO https://dl.k8s.io/release/v1.35.0/bin/linux/amd64/kubectl

chmod +x ./kubectl

sudo mv ./kubectl /usr/local/bin/kubectl

kubectl version --client
```


## 5. Install eksctl

eksctl is a command-line tool used to create and manage
Amazon EKS clusters.

### Download and Extract eksctl

```bash
curl --silent --location \
  "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \
  | tar xz -C /tmp
```

### Move eksctl to the System Path

```bash
sudo mv /tmp/eksctl /usr/local/bin/
```

### Verify Installation

```bash
eksctl version
```
### Complete eksctl Installation Commands

```bash
curl --silent --location \
  "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \
  | tar xz -C /tmp

sudo mv /tmp/eksctl /usr/local/bin/

eksctl version
```
## 6. Configure AWS Credentials

Configure AWS credentials to allow eksctl to communicate
with AWS and provision the required infrastructure.

```bash
aws configure
```

Provide the following details:

- AWS Access Key ID
- AWS Secret Access Key
- Default region name: us-east-1
- Default output format: json

### Verify AWS Credentials

```bash
aws sts get-caller-identity
```

## 7. Configure IAM Permissions

Create an IAM Role with the required permissions and attach
it to the EC2 instance used as the bootstrap system.

If the bootstrap system is outside AWS, use authorized
AWS credentials with programmatic access.

### Required IAM Permissions

- IAM
- EC2
- VPC
- CloudFormation
- EKS
- Auto Scaling

Note: If an IAM Role with sufficient permissions is already
attached to the EC2 instance, configuring access keys using
aws configure is not necessary.

## 8. Create EKS Cluster

```bash
eksctl create cluster \
  --name shoaib-cluster \
  --region us-east-1 \
  --version 1.35 \
  --nodegroup-name eks-node-group \
  --node-type t2.medium \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 6 \
  --zones us-east-1a,us-east-1b
```


### Cluster Configuration

| Parameter | Value |
|-----------|-------|
| Cluster Name | shoaib-cluster |
| AWS Region | us-east-1 |
| Kubernetes Version | 1.35 |
| Node Group Name | eks-node-group |
| Instance Type | t2.medium |
| Desired Nodes | 2 |
| Minimum Nodes | 2 |
| Maximum Nodes | 6 |
| Availability Zones | us-east-1a, us-east-1b |

eksctl automatically provisions the required infrastructure,
including the EKS cluster, networking resources, IAM roles,
and worker nodes.

## 8. Update Kubeconfig

Configure kubectl to communicate with the EKS cluster.

```bash
aws eks update-kubeconfig --region us-east-1 --name shoaib-cluster
```

### Verify Current Context

```bash
kubectl config current-context
```

## 9. Verify the Kubernetes Cluster

### Check Cluster Information

```bash
kubectl cluster-info
```

### Check Worker Nodes

```bash
kubectl get nodes
```

### Check Detailed Node Information

```bash
kubectl get nodes -o wide
```

### Check Pods Across All Namespaces

```bash
kubectl get pods -A
```

The worker nodes should be in the Ready state.

## 10. Basic Kubernetes Commands

| Command | Purpose |
|---------|---------|
| kubectl cluster-info | Display cluster information |
| kubectl get nodes | List worker nodes |
| kubectl get nodes -o wide | Display detailed node information |
| kubectl get pods | List Pods |
| kubectl get pods -A | List Pods across all namespaces |
| kubectl get rs | List ReplicaSets |
| kubectl get deployments | List Deployments |
| kubectl get svc | List Services |
| kubectl get ns | List namespaces |
| kubectl get all | List common Kubernetes resources |
| kubectl version | Display Kubernetes versions |

## 11. Kubernetes Architecture Flow

```text
Administrator
      |
    kubectl
      |
 Control Plane
      |
  Worker Nodes
      |
     Pods
      |
  Containers
```

## 12. Cleanup

Delete the EKS cluster when it is no longer required
to avoid unnecessary AWS charges.

```bash
eksctl delete cluster \
  --name shoaib-cluster \
  --region us-east-1 \
  --wait
```

### Verify Cluster Deletion

```bash
eksctl get cluster --region us-east-1
```

## Key Learning Outcomes

- Kubernetes fundamentals
- Kubernetes architecture
- Control Plane and Worker Nodes
- Amazon EKS
- IAM Role and AWS credentials configuration
- kubectl installation
- eksctl installation
- EKS cluster creation
- Kubeconfig configuration
- Cluster verification
- Basic Kubernetes commands

## Next Lab

Day 2 – Kubernetes Workloads

Understanding Pods, ReplicaSets, Deployments,
scaling, self-healing, rolling updates, and rollbacks.

## Author

**Shoaib Ali Bhat**  
Cloud & DevOps Engineer