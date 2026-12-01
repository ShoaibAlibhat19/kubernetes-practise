# Day 5 – Kubernetes Cluster Autoscaler

## Overview

This hands-on lab demonstrates automatic scaling of Amazon EKS
worker nodes using Kubernetes Cluster Autoscaler (CA), integrated
with Horizontal Pod Autoscaler (HPA).

HPA automatically scales the number of Pods, while Cluster
Autoscaler automatically scales the number of worker nodes
when the existing nodes have insufficient resources.

## 1. What is Cluster Autoscaler?

Cluster Autoscaler is a Kubernetes component that automatically
increases or decreases the number of worker nodes in a cluster
according to Pod scheduling requirements.

### Key Features

- Automatic worker node scaling
- Detection of unschedulable Pods
- Integration with AWS Auto Scaling Groups
- Efficient infrastructure utilization
- Automatic scale-up and scale-down
- Integration with Horizontal Pod Autoscaler
- Cloud infrastructure cost optimization

## 2. HPA vs Cluster Autoscaler

| Feature | HPA | Cluster Autoscaler |
|---------|-----|--------------------|
| Full Form | Horizontal Pod Autoscaler | Cluster Autoscaler |
| Scaling Resource | Pods | Worker Nodes |
| Scaling Condition | Resource metrics | Pod scheduling requirements |
| Scaling Level | Application | Infrastructure |
| AWS ASG Integration | No | Yes |
| Metrics Server Required | For CPU and memory metrics | No |

## 3. Prerequisites

- Running Amazon EKS cluster
- Kubernetes v1.35
- kubectl configured
- AWS CLI configured
- EKS managed node group
- Metrics Server for HPA
- Required IAM permissions
- Bash and curl for load testing

## 4. Directory Structure

```text
Day-5-Cluster-Autoscaler/
├── deployment.yml
├── service.yml
├── hpa.yml
├── test.sh
└── README.md
```

## 5. Verify Kubernetes Cluster

Check the Kubernetes version:

```bash
kubectl version
```

Verify the existing worker nodes:

```bash
kubectl get nodes
```

List EKS clusters:

```bash
aws eks list-clusters
```

List node groups:

```bash
aws eks list-nodegroups --cluster-name <cluster-name>
```

## 6. Configure Node Group Scaling

Configure the minimum, maximum and desired number of worker nodes
in the EKS managed node group.

### Node Group Configuration

| Parameter | Value |
|-----------|-------|
| Minimum Nodes | 2 |
| Desired Nodes | 2 |
| Maximum Nodes | 6 |

### Method 1: Using AWS Management Console

1. Open Amazon EKS.
2. Select your cluster.
3. Navigate to the Compute tab.
4. Select the managed node group.
5. Edit the node group scaling configuration.
6. Set minimum size to 2.
7. Set desired size to 2.
8. Set maximum size to 6.
9. Save the configuration.

### Method 2: Using AWS CLI

```bash
aws eks update-nodegroup-config \
  --cluster-name <cluster-name> \
  --nodegroup-name <nodegroup-name> \
  --scaling-config minSize=2,maxSize=6,desiredSize=2 \
  --region us-east-1
```

Replace the cluster name, node group name and region with
your own configuration.

Verify the scaling configuration:

```bash
aws eks describe-nodegroup \
  --cluster-name <cluster-name> \
  --nodegroup-name <nodegroup-name> \
  --query "nodegroup.scalingConfig" \
  --region us-east-1
```

## 7. Install Metrics Server

Metrics Server collects CPU and memory utilization metrics
required by Horizontal Pod Autoscaler.

### Method 1: Using kubectl

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

### Method 2: Using Amazon EKS Add-ons

1. Open Amazon EKS.
2. Select your cluster.
3. Navigate to the Add-ons tab.
4. Click Get more add-ons.
5. Select Metrics Server.
6. Select a compatible version.
7. Complete the installation.

Use either installation method, not both.

### Verify Metrics Server

```bash
kubectl get pods -n kube-system
kubectl top nodes
kubectl top pods
```

## 8. Configure IAM Permissions

Cluster Autoscaler requires AWS IAM permissions to discover,
describe and modify the capacity of Auto Scaling Groups.

The required permissions include:

- autoscaling:DescribeAutoScalingGroups
- autoscaling:DescribeAutoScalingInstances
- autoscaling:DescribeLaunchConfigurations
- autoscaling:DescribeScalingActivities
- autoscaling:DescribeTags
- autoscaling:SetDesiredCapacity
- autoscaling:TerminateInstanceInAutoScalingGroup
- ec2:DescribeImages
- ec2:DescribeInstanceTypes
- ec2:DescribeLaunchTemplateVersions
- ec2:GetInstanceTypesFromInstanceRequirements
- eks:DescribeNodegroup

Configure an IAM policy containing the required permissions
and associate it with the Cluster Autoscaler workload using
IAM Roles for Service Accounts (IRSA) or EKS Pod Identity.

For security, restrict scaling permissions to the Auto Scaling
Groups belonging to your Kubernetes cluster.

## 9. Verify Auto Scaling Group Tags

Cluster Autoscaler uses AWS Auto Scaling Group tags to
automatically discover the node groups associated with
the Kubernetes cluster.

Navigate to:

AWS Console → EC2 → Auto Scaling Groups → Select ASG → Tags

Verify the following tags:

| Key | Value |
|-----|-------|
| k8s.io/cluster-autoscaler/enabled | true |
| k8s.io/cluster-autoscaler/<cluster-name> | owned |

Replace `<cluster-name>` with your actual EKS cluster name.

Add the tags if they are missing.

## 10. Install Cluster Autoscaler

The Cluster Autoscaler minor version should match the
Kubernetes cluster minor version.

For Kubernetes v1.35, use Cluster Autoscaler v1.35.x.

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/autoscaler/cluster-autoscaler-1.35.0/cluster-autoscaler/cloudprovider/aws/examples/cluster-autoscaler-autodiscover.yaml
```

This manifest creates the required Kubernetes resources,
including:

- Deployment
- ServiceAccount
- ClusterRole
- ClusterRoleBinding
- Role
- RoleBinding

## 11. Configure Cluster Autoscaler

Edit the Cluster Autoscaler Deployment:

```bash
kubectl edit deployment cluster-autoscaler -n kube-system
```

Locate the container command section and configure the
following arguments:

```yaml
command:
  - ./cluster-autoscaler
  - --v=4
  - --stderrthreshold=info
  - --cloud-provider=aws
  - --skip-nodes-with-local-storage=false
  - --expander=least-waste
  - --node-group-auto-discovery=asg:tag=k8s.io/cluster-autoscaler/enabled,k8s.io/cluster-autoscaler/<cluster-name>
```

Replace `<cluster-name>` with your actual EKS cluster name.

Verify that the container image uses a version compatible
with your Kubernetes cluster.

Save and exit the editor.

## 12. Configure AWS Region

Configure the AWS region explicitly if Cluster Autoscaler
cannot automatically determine the region.

```bash
kubectl set env deployment/cluster-autoscaler \
  -n kube-system \
  AWS_REGION=us-east-1 \
  AWS_DEFAULT_REGION=us-east-1
```

Replace `us-east-1` with your cluster region.

## 13. Verify Cluster Autoscaler

Check the Deployment:

```bash
kubectl get deployment cluster-autoscaler -n kube-system
```

Check the Pod status:

```bash
kubectl get pods -n kube-system | grep cluster-autoscaler
```

The Cluster Autoscaler Pod should be in Running status.

Check the logs:

```bash
kubectl logs -n kube-system deployment/cluster-autoscaler
```

Monitor logs continuously:

```bash
kubectl logs -f -n kube-system deployment/cluster-autoscaler
```

If the Pod enters CrashLoopBackOff, check the logs, IAM
permissions, AWS region and node group discovery configuration.

## 14. Create Deployment

Deploy the Nginx application with CPU and memory resource
requests and limits.

```bash
kubectl apply -f deployment.yml
```

Verify the Deployment and Pods:

```bash
kubectl get deployments
kubectl get pods
```

Resource requests are important because the Kubernetes
scheduler uses them to determine whether sufficient
resources are available on a worker node.

## 15. Create Service

Create a LoadBalancer Service to expose the Nginx application
externally through an AWS Load Balancer.

```bash
kubectl apply -f service.yml
```

Verify the Service:

```bash
kubectl get svc
```

Copy the Load Balancer DNS name displayed under EXTERNAL-IP.

## 16. Create Horizontal Pod Autoscaler

```bash
kubectl apply -f hpa.yml
```

### HPA Configuration

| Parameter | Value |
|-----------|-------|
| Target Deployment | nginx-hpa |
| Minimum Replicas | 2 |
| Maximum Replicas | 50 |
| Target CPU Utilization | 1% |
| CPU Request | 250m |
| CPU Limit | 500m |
| Memory Request | 128Mi |
| Memory Limit | 256Mi |

Verify HPA:

```bash
kubectl get hpa
kubectl describe hpa nginx-hpa
```

### Quick Autoscaling Demonstration

The target CPU utilization is set to 1% to make HPA
more sensitive to CPU usage during the practical lab.

```yaml
target:
  type: Utilization
  averageUtilization: 1
```

This makes it easier to demonstrate Pod scaling with
minimal application load.

When additional Pods cannot be scheduled due to insufficient
node resources, Cluster Autoscaler can provision additional nodes.

**Note:** A target CPU utilization of 1% is intended only
for demonstration purposes and is not recommended for
production workloads.

## 17. Generate Application Load

The test.sh file contains a Bash script that uses nested
for loops and curl requests to generate application traffic.

Retrieve the Load Balancer DNS name:

```bash
kubectl get svc
```

Edit the script:

```bash
vi test.sh
```

Replace the existing Load Balancer URL with your own
AWS Load Balancer endpoint.

Only perform load testing against your own authorized
practice environment. Keep request concurrency low and
monitor resource consumption and AWS costs.

Provide execution permission:

```bash
chmod +x test.sh
```

Run the script after reviewing its request count and concurrency:

```bash
./test.sh
```

## 18. Monitor Pod Autoscaling

Monitor HPA:

```bash
kubectl get hpa -w
```

Monitor Pods:

```bash
kubectl get pods -w
```

Check resource utilization:

```bash
kubectl top pods
kubectl top nodes
```

When CPU utilization exceeds the configured target
sufficiently, HPA creates additional Pod replicas.

If the existing nodes do not have sufficient resources,
some Pods remain in Pending status.

## 19. Verify Pending Pods

```bash
kubectl get pods
```

Describe a Pending Pod:

```bash
kubectl describe pod <pending-pod-name>
```

Example scheduling event:

```text
0/2 nodes are available: 2 Insufficient cpu.
```

This indicates that the existing worker nodes do not
have sufficient available CPU capacity to schedule
the additional Pod.

Cluster Autoscaler detects unschedulable Pods and
determines whether adding nodes would resolve the
scheduling problem.

## 20. Monitor Node Autoscaling

Monitor worker nodes:

```bash
kubectl get nodes -w
```

Monitor Cluster Autoscaler logs:

```bash
kubectl logs -f -n kube-system deployment/cluster-autoscaler
```

Check Pod distribution across nodes:

```bash
kubectl get pods -o wide
```

### Expected Behaviour

1. Application CPU utilization increases.
2. HPA increases the number of Pod replicas.
3. Existing worker nodes reach their available capacity.
4. Additional Pods remain Pending.
5. Cluster Autoscaler detects unschedulable Pods.
6. Cluster Autoscaler increases the desired ASG capacity.
7. AWS provisions additional EC2 instances.
8. New worker nodes join the EKS cluster.
9. Pending Pods are scheduled on available nodes.

Node scaling continues only within the configured maximum
node group size.

## 21. Verify AWS Auto Scaling Group

Navigate to:

AWS Console → EC2 → Auto Scaling Groups

Select the Auto Scaling Group associated with your
EKS managed node group.

Verify:

- Minimum capacity
- Desired capacity
- Maximum capacity
- Instance management
- Scaling activity history

The desired capacity should increase when Cluster Autoscaler
successfully triggers a node scale-up.

## 22. Observe Automatic Scale-Down

Stop the application load or allow the load testing
script to complete.

Restore the HPA CPU utilization target to 50%:

```yaml
averageUtilization: 50
```

Apply the updated configuration:

```bash
kubectl apply -f hpa.yml
```

Monitor HPA and Pods:

```bash
kubectl get hpa -w
```

```bash
kubectl get pods -w
```

Monitor worker nodes:

```bash
kubectl get nodes -w
```

When resource utilization decreases, HPA gradually reduces
the number of Pod replicas.

Cluster Autoscaler evaluates whether underutilized nodes
can be removed without affecting Pod scheduling.

If the Pods can be safely rescheduled onto other nodes,
Cluster Autoscaler reduces the node group capacity.

Scale-down may take several minutes and depends on
the configured delays, node utilization, Pod scheduling
constraints and minimum node group size.

## 23. Complete Autoscaling Workflow

```text
         Application Load (test.sh)
                     |
                     v
             AWS Load Balancer
                     |
                     v
              Nginx Application
                     |
                     v
          CPU Utilization Increases
                     |
                     v
              Metrics Server
                     |
                     v
       Horizontal Pod Autoscaler (HPA)
                     |
                     v
          Additional Pods Created
                     |
                     v
        Insufficient Node Resources
                     |
                     v
               Pending Pods
                     |
                     v
          Cluster Autoscaler (CA)
                     |
                     v
          AWS Auto Scaling Group
                     |
                     v
         New EC2 Worker Nodes Added
                     |
                     v
          Pending Pods Scheduled
```

## 24. Troubleshooting

| Problem | Possible Reason |
|---------|-----------------|
| HPA shows unknown CPU metrics | Metrics Server unavailable |
| HPA does not scale | CPU utilization below target |
| Cluster Autoscaler CrashLoopBackOff | Region, IAM or configuration issues |
| Cluster Autoscaler AccessDenied | Missing IAM permissions |
| Node group not discovered | Missing ASG discovery tags |
| Pending Pods | Insufficient CPU or memory |
| Nodes not scaling | Maximum ASG capacity reached |
| Version compatibility issues | Kubernetes and Autoscaler minor version mismatch |
| Nodes not scaling down | Scheduling constraints, minimum size or scale-down delays |

### Useful Troubleshooting Commands

```bash
kubectl get nodes
kubectl get pods -A
kubectl get hpa
kubectl top nodes
kubectl top pods
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl logs -n kube-system deployment/cluster-autoscaler
```

## 25. Clean Up Resources

Delete the Horizontal Pod Autoscaler:

```bash
kubectl delete -f hpa.yml
```

Delete the LoadBalancer Service:

```bash
kubectl delete -f service.yml
```

Delete the Deployment:

```bash
kubectl delete -f deployment.yml
```

Remove Cluster Autoscaler if it is no longer required:

```bash
kubectl delete -f https://raw.githubusercontent.com/kubernetes/autoscaler/cluster-autoscaler-1.35.0/cluster-autoscaler/cloudprovider/aws/examples/cluster-autoscaler-autodiscover.yaml
```

After removing Cluster Autoscaler, manually restore the node
group capacity if additional nodes are still running.

Delete the EKS cluster and associated AWS resources if
they are no longer required to avoid unnecessary charges.

## 26. Learning Outcomes

- Understanding Kubernetes Cluster Autoscaler
- Understanding HPA and Cluster Autoscaler integration
- Configuring EKS managed node group scaling
- Configuring AWS IAM permissions
- Understanding ASG discovery tags
- Installing and configuring Cluster Autoscaler
- Configuring AWS region
- Generating application load using Bash scripting
- Understanding Pending and unschedulable Pods
- Monitoring automatic Pod scaling
- Monitoring automatic worker node scaling
- Understanding automatic infrastructure scale-down
- Troubleshooting Kubernetes autoscaling issues

## Conclusion

Horizontal Pod Autoscaler and Cluster Autoscaler work
together to provide application-level and infrastructure-level
autoscaling in Kubernetes.

HPA adjusts the number of Pod replicas based on observed
resource utilization, while Cluster Autoscaler adjusts
the number of worker nodes based on Pod scheduling
requirements.

Together, they improve application scalability, availability,
infrastructure utilization and cloud cost efficiency.

---

## Author

**Shoaib Ali Bhat**  
Cloud & DevOps Engineer

This repository is part of my hands-on Kubernetes and DevOps
learning journey, focused on implementing real-world cloud
infrastructure, automation, and container orchestration.