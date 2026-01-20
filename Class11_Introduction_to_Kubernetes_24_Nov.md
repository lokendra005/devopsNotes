# Kubernetes Container Orchestration Platform

Kubernetes serves as a **container orchestration platform** that manages containers at enterprise scale.
It automates container deployment, scheduling, scaling, networking, and maintenance across a cluster of machines.

---

# 1. Kubernetes Core Capabilities

Kubernetes orchestrates containers through several fundamental features:

## 1.1 Automatic Resource Allocation

* In Kubernetes, containers are not created directly.
* Kubernetes schedules **pods**, which internally contain containers.
* Kubernetes automatically determines:

  * Which node should host a pod
  * Optimal resource distribution
  * Efficient workload placement

## 1.2 Automatic Recovery and Health Management

* If a pod crashes or becomes unhealthy:

  * Kubernetes automatically recreates it.
  * A replacement pod may be created on a different node.
* This maintains **desired state = actual state**.

## 1.3 Scaling Mechanisms

Kubernetes provides three scaling approaches:

1. Horizontal Pod Autoscaling (HPA) – scaling based on CPU/Memory utilization.
2. Vertical Pod Autoscaling (VPA) – modifying resource requests/limits.
3. Cluster Autoscaler – automatically adding or removing nodes.

## 1.4 Traffic Distribution and Service Location

* Kubernetes Services offer stable endpoints for pod access.
* Kubernetes distributes traffic across pods.
* Service discovery enables pods to locate each other using:

  * DNS names
  * Virtual IPs (ClusterIP)

## 1.5 Task Execution

* Kubernetes supports **Jobs** for finite work or background processing.
* Supports **CronJobs** for scheduled tasks (similar to Linux cron).

## 1.6 Sensitive Data Management

* Kubernetes can securely store and manage:

  * Passwords
  * Tokens
  * Certificates
* Secrets are mounted into pods or injected as environment variables.

---

# 2. Kubernetes Cluster Architecture

A Kubernetes cluster consists of **two node categories**:

1. **Control Plane (Master Node)**
2. **Worker Nodes (Data Plane)**

Critical point:
**Pods are always created on worker nodes.**
The master node only manages and coordinates pod creation.

Architecture diagram:
![Kubernetes Architecture Diagram](image-7.png)

---

# 3. Control Plane Components

The control plane includes the following major services:

## 3.1 API Server

The API server serves as the central gateway for all Kubernetes operations.

Responsibilities:

* Accepts REST requests from kubectl or any client
* Authentication (verifying user identity)
* Authorization (checking permissions)
* Validation (schema verification)
* Admission control
* Communicates with the etcd database (CRUD on cluster objects)
* Notifies other components (scheduler, controller) about changes

All Kubernetes operations flow through the API server.

## 3.2 etcd

* A distributed key-value store
* Stores the complete cluster state

  * Nodes
  * Pods
  * ConfigMaps
  * Secrets
  * Deployments, etc.
* etcd is the **authoritative source** for Kubernetes.

## 3.3 Scheduler

* Determines **which node** a pod will execute on.
* The scheduler does not execute pods; it only decides placement.
* Decisions consider:

  * Resource availability (CPU, RAM)
  * Taints and tolerations
  * Node affinity / anti-affinity
  * Pod topology constraints

## 3.4 Controller Manager

* Maintains **desired state = actual state**.
* Example controllers:

  * Node controller
  * Deployment controller
  * ReplicaSet controller
  * Job controller
* If a pod is deleted or crashes:

  * Controller recreates it to achieve the specified desired state.

---

# 4. Worker Node (Data Plane) Components

Worker nodes host the actual application workloads.

Note: "All data plane components are also present in the control plane."

Worker node includes:

## 4.1 Kubelet

* Agent executing on every worker node.
* Communicates with API server.
* Receives instructions:

  * Create pod
  * Delete pod
  * Update pod
* Transmits instructions to the container runtime (CRI).
* Reports health and status back to API server.

## 4.2 Kube-Proxy

* Manages network rules on worker nodes.
* Configures IP tables or IPVS rules.
* Handles internal load balancing between pods.
* Ensures service-to-pod traffic routing.

## 4.3 Container Runtime

* Executes containers.
* Popular runtimes:

  * containerd
  * CRI-O
  * Docker (deprecated directly, but Docker > containerd still works)
* Kubelet interacts with the runtime using the CRI (Container Runtime Interface).

---

# 5. Kubernetes Request Processing Flow

1. You execute:

   ```bash
   kubectl run diptippod --image=nginx
   ```
2. kubectl sends a REST request to **API server**.
3. API server:

   * Authenticates the request
   * Authorizes access
   * Validates the manifest
4. API server writes the pod object into **etcd**.
5. Scheduler detects an **unscheduled pod** and selects a worker node.
6. Scheduler updates pod status in etcd with the selected node.
7. API server notifies **kubelet** on that worker node.
8. Kubelet instructs the **container runtime** to create containers inside the pod.
9. Pod begins running on the worker node.
10. Controllers continuously compare:

    * desired state → pod should exist
    * actual state → pod is running
11. If pod crashes:

    * Controller recreates it on the same or different node.

---

# 6. Pod Fundamentals

A **pod is the smallest deployable unit** in Kubernetes.

Note:

> A pod is a group of one or more containers

Detailed explanation:

* A pod can contain one or multiple tightly coupled containers.
* Containers within the same pod share:

  * Network namespace
  * Storage volumes
  * IPC namespace
* They communicate via localhost.

Pods are not designed to be durable; they are ephemeral objects.
Higher-level objects like Deployments maintain pod replicas.

---

# 7. Essential Commands

## Set hostname

```bash
sudo su
set-hostname control-plane
```

## Check nodes

```bash
kubectl get node
```

## Create pod

```bash
kubectl run diptippod --image=nginx
```

## Describe pod

```bash
kubectl describe pod diptippod
```

---

# 8. Scheduler → Kubelet → Runtime Interaction

When a pod object is created in etcd:

* Scheduler evaluates which node can accommodate it.
* Scheduler transmits the decision to API server.
* API server updates the pod with `nodeName=<selected-node>`.
* Kubelet on that node watches the API server for assigned pods.
* Kubelet uses CRI to instruct container runtime to start containers.
* Runtime retrieves image (if not present) and creates container sandbox.
* Kubelet continuously monitors container health.

---

# 9. Kubernetes Declarative State Management

Declare:

```yaml
replicas: 3
```

Kubernetes ensures **always 3 pods running**.
If 1 pod crashes:

* Controller recreates it.

If a node fails:

* Scheduler reschedules pods on available nodes.

---

# 10. Complete Workflow Summary

1. You write a manifest or execute kubectl command.
2. kubectl → API server (REST request).
3. API server → authentication → authorization → validation.
4. API server → writes object to etcd.
5. Scheduler identifies node for pod.
   Scheduler is triggered by etcd event-driven architecture.
   No manual invocation needed since it's event-driven.
6. API server updates pod metadata.
7. Kubelet on target node receives instructions.
8. Kubelet → CRI → container runtime → creates container.
9. Pod becomes running.
10. Controller ensures pods match desired state.

---
