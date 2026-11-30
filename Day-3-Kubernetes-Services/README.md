# Day 3 – Kubernetes Services

## Overview

This hands-on lab demonstrates Kubernetes Services and how
they provide stable network access to applications running
inside Kubernetes Pods.

It covers ClusterIP, NodePort, LoadBalancer, labels and
selectors, service ports, and internal and external
application access.

## Repository Structure

```text
Day-3-Kubernetes-Services/
├── deployment.yml
├── clusterip.yml
├── nodeport.yml
├── loadbalancer.yml
└── README.md
```

## Prerequisites

- Running Kubernetes cluster
- kubectl installed and configured
- Basic understanding of Pods, ReplicaSets, and Deployments
- Amazon EKS cluster for cloud LoadBalancer practice

## 1. Introduction to Kubernetes Services

A Kubernetes Service provides a stable network endpoint
to access a group of Pods.

Pods are temporary resources, and their IP addresses can
change when they are deleted or recreated.

### Why Do We Need Services?

- Provides a stable IP address and DNS name.
- Distributes traffic among matching Pods.
- Enables communication between applications.
- Provides internal and external application access.
- Eliminates dependency on individual Pod IP addresses.

## 2. Create a Deployment

Before creating a Service, we need an application running
inside Kubernetes Pods.

The Deployment creates and maintains three Nginx Pods.

```bash
kubectl apply -f deployment.yml
```

### Verify the Deployment

```bash
kubectl get deployments
kubectl get rs
kubectl get pods
kubectl get pods -o wide
```

### Verify Pod Labels

```bash
kubectl get pods --show-labels
```

All three Services use the following selector to identify
the Nginx Pods:

```yaml
selector:
  app: web
```

**Note:** We need to apply at least two YAML files for
this lab: one Deployment and one Service.

The Deployment creates the application Pods, while the
Service provides network access to those Pods.

The same Deployment can be used for all three Service types.

## 3. ClusterIP Service

ClusterIP is the default Kubernetes Service type.
It provides a stable internal IP address for accessing
applications within the Kubernetes cluster.

### Create a ClusterIP Service

```bash
kubectl apply -f clusterip.yml
```

### Verify the Service

```bash
kubectl get svc
kubectl describe svc web-server-clusterip
```

### Access the Application

Create a temporary Pod inside the cluster to test
the ClusterIP Service.

```bash
kubectl run test-pod --image=busybox:1.36 --restart=Never -it --rm -- sh
```

Execute the following command inside the temporary Pod:

```bash
wget -qO- http://web-server-clusterip
```

Exit the temporary Pod:

```bash
exit
```

### Traffic Flow

```text
Client Pod
    |
ClusterIP Service
    |
    ├── Nginx Pod 1
    ├── Nginx Pod 2
    └── Nginx Pod 3
```

### Use Cases

- Communication between microservices.
- Internal backend applications.
- Applications that do not require external access.

**Limitation:** ClusterIP does not directly expose
applications outside the Kubernetes cluster.

To access applications through a worker node's IP address,
we can use NodePort.

### Delete the ClusterIP Service

```bash
kubectl delete -f clusterip.yml
```

## 4. NodePort Service

NodePort exposes an application through a specific port
on each Kubernetes worker node.

It also provides the internal accessibility of ClusterIP.

The default NodePort range is 30000–32767.

### Create a NodePort Service

```bash
kubectl apply -f nodeport.yml
```

### Verify the Service

```bash
kubectl get svc
kubectl describe svc web-server-nodeport
```

### Get Worker Node IP Addresses

```bash
kubectl get nodes -o wide
```

### Access the Application

Access the application using a reachable worker node
IP address and the configured NodePort.

```text
http://<worker-node-ip>:30080
```

Alternatively, use curl:

```bash
curl http://<worker-node-ip>:30080
```

### AWS Security Group Configuration

For external access on Amazon EKS, the worker node
must be reachable, and its Security Group must allow
inbound TCP traffic on port 30080.

Allow traffic only from the required source IP address
or trusted network.

### Traffic Flow

```text
Client
    |
Worker Node IP:30080
    |
NodePort Service
    |
    ├── Nginx Pod 1
    ├── Nginx Pod 2
    └── Nginx Pod 3
```

### Use Cases

- Development and testing environments.
- Direct application access through worker nodes.
- Temporary application exposure.

**Limitation:** NodePort requires clients to use a
reachable worker node IP address and a specific port.
It does not independently provide an external load balancer.

To provide a dedicated load balancer endpoint, we can
use a LoadBalancer Service.

### Delete the NodePort Service

```bash
kubectl delete -f nodeport.yml
```

## 5. LoadBalancer Service

A LoadBalancer Service exposes an application through
a load balancer provided by the cloud platform.

In Amazon EKS, a compatible AWS load balancer
integration provisions and manages the load balancer.

### Create a LoadBalancer Service

```bash
kubectl apply -f loadbalancer.yml
```

### Verify the Service

```bash
kubectl get svc
kubectl describe svc web-server-loadbalancer
```

### Monitor Load Balancer Creation

```bash
kubectl get svc web-server-loadbalancer -w
```

Initially, the EXTERNAL-IP field may display <pending>
while the cloud load balancer is being provisioned.

Once provisioning is completed, an external IP address
or DNS hostname will be displayed.

### Access the Application

Copy the load balancer DNS hostname from the
EXTERNAL-IP column and access it through a browser.

```text
http://<load-balancer-dns>
```

Alternatively, use curl:

```bash
curl http://<load-balancer-dns>
```

### Traffic Flow

```text
Client
    |
AWS Load Balancer
    |
Kubernetes Service
    |
    ├── Nginx Pod 1
    ├── Nginx Pod 2
    └── Nginx Pod 3
```

### Use Cases

- Production applications.
- Public-facing web applications.
- Applications requiring a dedicated load balancer.
- Applications requiring stable external access.

**Advantage:** LoadBalancer provides a dedicated network
endpoint without requiring clients to know individual
worker node IP addresses.

**Limitation:** Cloud load balancers may incur additional
charges and require cloud provider integration.

A LoadBalancer Service may be internet-facing or internal,
depending on its cloud configuration.

### Delete the LoadBalancer Service

```bash
kubectl delete -f loadbalancer.yml
```

## 6. Understanding Service Ports

Kubernetes Services use different port configurations
to establish communication between clients and Pods.

### Port

The port on which the Kubernetes Service receives traffic.

### TargetPort

The port on the destination Pod to which the Service
forwards traffic.

### NodePort

The port exposed on Kubernetes worker nodes for accessing
the application through a NodePort Service.

### ContainerPort

The port declared in the Pod specification on which
the container application is expected to listen.

Declaring containerPort does not automatically expose
the application outside the Pod.

### Example

```yaml
ports:
- port: 80
  targetPort: 80
  nodePort: 30080
  protocol: TCP
```

### Traffic Flow

```text
Client
    |
Node IP:30080 (nodePort)
    |
Service:80 (port)
    |
Pod:80 (targetPort)
    |
Nginx Container:80
```

## 7. Labels and Selectors

Labels identify Kubernetes resources, while selectors
allow Services to identify the Pods that receive traffic.

### Deployment Pod Label

```yaml
template:
  metadata:
    labels:
      app: web
```

### Service Selector

```yaml
selector:
  app: web
```

The Service selector must match the Pod labels.
Otherwise, the Service will not have the intended
backend Pods to forward traffic to.

### Verify Labels and Service Endpoints

```bash
kubectl get pods --show-labels
kubectl get pods -l app=web
kubectl get endpointslices
```

## 8. Comparison of Kubernetes Services

| Feature | ClusterIP | NodePort | LoadBalancer |
|---------|-----------|----------|--------------|
| Internal Access | Yes | Yes | Yes |
| External Access | No | Yes* | Yes* |
| Stable Service IP | Yes | Yes | Typically Yes |
| Worker Node Port | No | Yes | Usually Yes |
| Cloud Load Balancer | No | No | Yes |
| Default Service Type | Yes | No | No |
| Cloud Dependency | No | No | Usually Yes |
| Additional LB Cost | No | No | Yes |
| Common Use Case | Internal Communication | Testing | External Applications |

*External access depends on network connectivity,
Security Groups, and load balancer configuration.

## 9. Service Type Progression

```text
ClusterIP
    |
    | Provides internal cluster access
    | Limitation: No direct external access
    v
NodePort
    |
    | Provides access through Node IP and Port
    | Limitation: Depends on reachable Node IP and Port
    v
LoadBalancer
    |
    | Provides a dedicated load balancer endpoint
    | Eliminates direct dependency on Node IP addresses
```

Each Service type serves a different networking requirement.
The appropriate Service type depends on the application's
accessibility requirements.

## 10. Useful Kubernetes Service Commands

| Command | Purpose |
|---------|---------|
| kubectl get svc | List Services |
| kubectl get svc -o wide | Display detailed Service information |
| kubectl get svc -w | Monitor Service changes |
| kubectl get svc -A | List Services across all namespaces |
| kubectl describe svc | Display Service details |
| kubectl get endpointslices | Verify Service backends |
| kubectl get pods -o wide | Display Pod IP addresses |
| kubectl get nodes -o wide | Display Node IP addresses |
| kubectl get pods --show-labels | Display Pod labels |

## 11. Complete Practice Commands

Create the Deployment once:

```bash
kubectl apply -f deployment.yml

kubectl get pods
```

Apply the Service type you want to practise:

```bash
# ClusterIP
kubectl apply -f clusterip.yml

# NodePort
kubectl apply -f nodeport.yml

# LoadBalancer
kubectl apply -f loadbalancer.yml
```

### Verify All Resources

```bash
kubectl get deployments
kubectl get rs
kubectl get pods
kubectl get svc
kubectl get endpointslices
```

## 12. Cleanup

Delete the Services and Deployment after completing
the practice.

```bash
kubectl delete -f loadbalancer.yml
kubectl delete -f nodeport.yml
kubectl delete -f clusterip.yml
kubectl delete -f deployment.yml
```

### Verify Resource Deletion

```bash
kubectl get all
```

Verify that the AWS load balancer and associated resources
have also been removed to avoid unnecessary charges.

## Important Note

There is no need to create a separate Deployment for
each Service type.

Create the Deployment once and practise each Service
individually. All three Services can also exist
simultaneously and access the same application Pods.

## Key Learning Outcomes

- Kubernetes Services
- Stable Pod networking
- ClusterIP Service
- NodePort Service
- LoadBalancer Service
- Port, TargetPort, and NodePort
- Labels and Selectors
- Service Endpoints
- Internal and external application access
- AWS Load Balancer integration

## Technologies Used

- Kubernetes
- Amazon EKS
- kubectl
- Nginx
- YAML
- AWS Elastic Load Balancing

## Author

**Shoaib Ali Bhat**  
Cloud & DevOps Engineer