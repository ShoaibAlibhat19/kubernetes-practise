# Day 4 – Horizontal Pod Autoscaler (HPA)

## Overview

This hands-on lab demonstrates automatic scaling of Kubernetes Pods using Horizontal Pod Autoscaler (HPA) based on CPU utilization in an Amazon EKS cluster.

## 1. What is HPA?

Horizontal Pod Autoscaler (HPA) automatically increases or decreases the number of Pod replicas based on observed resource utilization, such as CPU and memory.

### Key Features

- Automatic Pod scaling
- CPU and memory-based scaling
- Improved application availability
- Efficient resource utilization
- Automatic scale-up and scale-down

## 2. Prerequisites

- Running Amazon EKS cluster
- kubectl configured
- AWS CLI configured
- Metrics Server
- Bash and curl for load testing

## 3. Directory Structure

```text
Day-4-Horizontal-Pod-Autoscaler/
├── deployment.yml
├── service.yml
├── hpa.yml
├── test.sh
└── README.md
```

## 4. Install Metrics Server

Metrics Server collects CPU and memory utilization metrics from Kubernetes Pods and Nodes. HPA uses these metrics to make automatic scaling decisions.

### Method 1: Using kubectl

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

### Method 2: Using Amazon EKS Add-ons

Metrics Server can also be installed directly through Amazon EKS Add-ons.

1. Open the AWS Management Console.
2. Navigate to Amazon EKS.
3. Select your Kubernetes cluster.
4. Open the Add-ons tab.
5. Click Get more add-ons.
6. Select Metrics Server.
7. Choose a compatible version.
8. Complete the installation.

**Note:** Use either installation method, not both.

### Verify Metrics Server

```bash
kubectl get pods -n kube-system
kubectl top nodes
kubectl top pods
```

## 5. Create Deployment

Deploy the Nginx application with CPU and memory resource requests and limits.

```bash
kubectl apply -f deployment.yml
```

Verify the Deployment and Pods:

```bash
kubectl get deployments
kubectl get pods
```

## 6. Create Service

Create a LoadBalancer Service to expose the Nginx application externally through an AWS Load Balancer.

```bash
kubectl apply -f service.yml
```

Verify the Service:

```bash
kubectl get svc
```

Wait until the Load Balancer DNS name appears under the EXTERNAL-IP column.

## 7. Create Horizontal Pod Autoscaler

```bash
kubectl apply -f hpa.yml
```

### HPA Configuration

| Parameter | Value |
|-----------|-------|
| Target Deployment | nginx-hpa |
| Minimum Replicas | 2 |
| Maximum Replicas | 10 |
| Target CPU Utilization | 50% |
| CPU Request | 250m |
| CPU Limit | 500m |
| Memory Request | 128Mi |
| Memory Limit | 256Mi |

Verify HPA:

```bash
kubectl get hpa
kubectl describe hpa nginx-hpa
```

### Quick Autoscaling Demonstration (Optional)

For a quick demonstration of HPA, temporarily change the target CPU utilization from 50% to 1% in the hpa.yml file.

```yaml
metrics:
- type: Resource
  resource:
    name: cpu
    target:
      type: Utilization
      averageUtilization: 1
```

Apply the updated configuration:

```bash
kubectl apply -f hpa.yml
```

With a CPU request of 250m, a target CPU utilization of 1% corresponds to 2.5m of CPU usage per Pod.

When the average CPU utilization exceeds the configured target sufficiently, HPA increases the number of Pod replicas.

This makes it easier to demonstrate automatic Pod scaling with minimal application load.

**Note:** This configuration is recommended only for learning and testing purposes. It does not change the HPA evaluation interval. Restore the target CPU utilization to 50% after completing the demonstration.

## 8. Generate Application Load

The test.sh file contains a Bash script that uses nested for loops and curl requests to generate application traffic.

### Configure Load Testing

Retrieve the Load Balancer DNS name:

```bash
kubectl get svc
```

Edit the test.sh file:

```bash
vi test.sh
```

Replace the existing Load Balancer URL with your own AWS Load Balancer endpoint.

Only perform load testing against your own authorized practice environment. Review the script and start with low request concurrency to avoid excessive resource consumption and AWS costs.

### Execute the Script

Provide execution permission:

```bash
chmod +x test.sh
```

Run the script:

```bash
./test.sh
```

## 9. Monitor Automatic Scaling

Monitor HPA continuously:

```bash
kubectl get hpa -w
```

Monitor Pod replicas in another terminal:

```bash
kubectl get pods -w
```

Check CPU and memory utilization:

```bash
kubectl top pods
```

Monitor the Deployment:

```bash
kubectl get deployment nginx-hpa -w
```

When the average CPU utilization exceeds the configured target sufficiently, HPA automatically increases the number of Pod replicas within the configured maximum replica limit.

## 10. Observe Scale-Down

After the load testing script completes, application CPU utilization gradually decreases.

Monitor HPA and Pods:

```bash
kubectl get hpa -w
```

```bash
kubectl get pods -w
```

HPA automatically reduces the number of Pod replicas toward the configured minimum when CPU utilization remains sufficiently low.

Scale-down may take several minutes because of the default stabilization window.

## 11. HPA Workflow

```text
Load Testing Script (test.sh)
              |
              v
      AWS Load Balancer
              |
              v
    Nginx Application Pods
              |
              v
   CPU Utilization Increases
              |
              v
 Metrics Server Collects Metrics
              |
              v
 HPA Evaluates CPU Utilization
              |
              v
Deployment Replica Count Increases
              |
              v
      New Pods Are Created
              |
              v
 Application Load Is Distributed
```

## 12. HPA Scaling Behaviour

| Condition | HPA Action |
|-----------|------------|
| CPU utilization sufficiently above target | Increases Pod replicas |
| CPU utilization near target | Maintains replica count |
| CPU utilization sufficiently below target | Decreases Pod replicas |
| Maximum replicas reached | Stops further scale-up |
| Minimum replicas reached | Stops further scale-down |

## 13. Clean Up Resources

Delete the Horizontal Pod Autoscaler:

```bash
kubectl delete -f hpa.yml
```

Delete the Service:

```bash
kubectl delete -f service.yml
```

Delete the Deployment:

```bash
kubectl delete -f deployment.yml
```

Deleting the LoadBalancer Service initiates the removal of its associated AWS Load Balancer.

## 14. Learning Outcomes

- Understanding Horizontal Pod Autoscaler
- Installing Metrics Server using kubectl
- Installing Metrics Server using Amazon EKS Add-ons
- Configuring CPU and memory resource requests and limits
- Implementing CPU-based Pod autoscaling
- Exposing applications using AWS Load Balancer
- Generating application load using Bash scripting
- Monitoring resource utilization
- Understanding automatic scale-up and scale-down
- Understanding minimum and maximum replica limits

## Conclusion

Horizontal Pod Autoscaler automatically adjusts the number of Pod replicas based on observed resource utilization, improving application scalability, availability, and resource efficiency.

HPA scales Pods horizontally, whereas Cluster Autoscaler scales the number of worker nodes in a Kubernetes cluster.

## Author
**Shoaib Ali Bhat**  
Cloud & DevOps Engineer