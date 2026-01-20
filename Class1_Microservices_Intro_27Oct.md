# Microservices Architecture and Core Concepts

## Understanding Microservices Architecture

**Microservices** represent an architectural approach that divides complex applications into **smaller, autonomous services that operate independently**.  
Every service is responsible for **a particular business function** and possesses the ability to be **built, released, and expanded on its own**.

### Monolithic Architecture Explained

- A **monolithic application** consolidates all components (user interface, server-side logic, business rules, and data storage) into **one cohesive deployment package**.
- When any component requires modification or encounters issues, the **whole system must be redeployed**.

### Transitioning from Monoliths to Microservices

- The microservices approach involves **breaking apart** monolithic systems into discrete, specialized services.
- Each microservice addresses **a single business function** and interacts with others via **API interfaces** (typically REST or gRPC protocols).

**Practical Illustration:**  
Consider an online shopping platform:
- `User-Service` manages user information and profiles.  
- `Order-Service` processes and tracks orders.  
- `Payment-Service` handles financial transactions.  

These services operate autonomously yet coordinate through API calls.

---

## DNS – Domain Name System

### DNS Fundamentals

**DNS (Domain Name System)** functions as **the Internet's directory service**.  
It converts **human-readable domain names** (such as `google.com`) into **numerical IP addresses** (like `142.250.183.68`) that network devices utilize for communication.

### The Necessity of DNS

DNS eliminates the need to memorize numerical addresses for every website, making web navigation practical and user-friendly.

**Key Benefits of DNS:**
- **Intuitive addressing** — Human-readable names replace numeric addresses.  
- **Massive scale support** — Handles countless websites efficiently.  
- **Traffic distribution** — Routes users to various server instances.  
- **Dynamic updates** — Server changes don't require domain name modifications.

**Conceptual Summary:**  
Humans work with **memorable names**, machines operate with **numeric addresses**, and **DNS bridges this gap**.

---

## Load Balancing

Once DNS converts a domain name to an IP address, requests typically route through a **Load Balancer**.

### Core Functions

A **Load Balancer** evenly spreads incoming requests across numerous server instances or service replicas, achieving:
- Continuous service availability
- Optimized response times
- Elimination of single points of failure

### Load Balancing Strategies

1. **Path-based Routing** — Directs requests according to URL patterns  
   Illustration:  
   `/api/users → User-Service`  
   `/api/orders → Order-Service`
2. **Instance-based Distribution** — Allocates requests across multiple replicas of the same service.

---

## Authentication vs Authorization

| Concept | Purpose | Real-world Example |
|---------|---------|-------------------|
| **Authentication** | Verifies **user identity**. | Login process using credentials. |
| **Authorization** | Controls **access permissions**. | Viewing your own email but not others'. |

**Authentication** confirms who you are.  
**Authorization** determines what actions you're permitted to perform.

Implementation approaches:
- **ACL (Access Control Lists)**
- **RBAC (Role-Based Access Control)**
- **Policy-based permissions**

> **Important:** **Authentication** must occur before **authorization** can be applied.

---

## Database per Service Pattern

- Every microservice maintains **its dedicated database**.
- A single service **may interact with multiple databases**,  
  however, **multiple services should never share a single database**.

**Rationale:**  
This pattern preserves **service independence**, **data sovereignty**, and **individual scalability**.

---

## Service Discovery

### Service Discovery Overview

**Service Discovery** enables microservices to **automatically locate and establish connections** with each other without requiring hardcoded network addresses.

### Why Service Discovery Matters

In modern cloud environments (containerized or orchestrated systems):
- Services **frequently start and stop**
- Network addresses **constantly change**

Therefore, services **announce their presence** to a **central registry** rather than using static configurations.

### Service Discovery Mechanism

1. **Service Registration:**  
   Upon startup, services register their location (e.g., "User-Service available at 10.0.2.15:8080").
2. **Service Query:**  
   When a service needs another, it requests information from the registry.
3. **Connection Establishment:**  
   The requesting service uses the registry-provided details to connect.

### Popular Service Discovery Solutions

- **Consul (HashiCorp)**
- **Eureka (Netflix)**
- **etcd (CoreOS)**
- **Zookeeper (Apache)**
- **Kubernetes DNS-based Discovery**

---

## Inter-Service Communication Patterns

Microservices interact through two primary methods:

### Synchronous Communication

- One service invokes another and **remains idle until receiving a response**.
- Similar to a **telephone conversation** — you speak and await a reply.

**Technologies:** REST, gRPC, GraphQL  
**Best for:** Time-sensitive operations such as authentication or transaction confirmation.

**Advantages:**
- Straightforward implementation  
- Instant feedback  

**Disadvantages:**
- Creates dependencies between services  
- Failures can cascade to dependent services  

---

### Asynchronous Communication

- Services **proceed without waiting** for responses.
- Messages flow through a **message broker** (such as Kafka or RabbitMQ).
- Comparable to **sending an email** — you dispatch and continue working.

**Technologies:** Kafka, RabbitMQ, AWS SQS/SNS  
**Best for:** Notifications, status updates, background processing.

**Advantages:**
- Reduced coupling between services  
- Enhanced scalability  
- Better fault tolerance  

**Disadvantages:**
- More complex architecture  
- Delayed or absent immediate confirmation  

---

### Asynchronous Communication Models

1. **Queue Model** — Messages queue up and process sequentially by individual consumers.  
   (Example: RabbitMQ)
2. **Pub/Sub Model** — Messages broadcast to all subscribed services.  
   (Example: Kafka, Google Pub/Sub)

> **Note:** Asynchronous communication **eliminates the need for load balancers** — the **message broker manages distribution**.

---

## Event Logging and Tracking

**Event Logging** involves **capturing and storing information** about system events, including:
- Which service instance processed a request
- Request processing duration
- Success or failure status

These records facilitate:
- Performance analysis
- Problem diagnosis
- Service activity auditing

Common Tools: **ELK Stack (Elasticsearch, Logstash, Kibana)**, **Prometheus**, **Grafana**

---

## The 12-Factor App Methodology

The **12-Factor App** methodology outlines **guidelines** for developing **cloud-native applications** that scale effectively, remain maintainable, and transfer easily between environments.  
Developed by **Heroku's engineering team**.

### The Twelve Principles

1. **Codebase** — Single codebase managed in version control (Git), deployed to multiple environments.  
2. **Dependencies** — Clearly specify and separate dependencies.  
3. **Configuration** — Externalize configuration through environment variables, avoid hardcoding.  
4. **Backing Services** — Consider external services (databases, message queues) as attached resources.  
5. **Build, Release, Run** — Strictly separate build, release, and runtime phases.  
6. **Processes** — Execute applications as stateless processes.  
7. **Port Binding** — Expose services through port binding (e.g., `localhost:5000`).  
8. **Concurrency** — Scale horizontally by spawning additional processes.  
9. **Disposability** — Enable rapid startup and clean shutdown for efficient scaling.  
10. **Dev/Prod Parity** — Minimize differences between development and production environments.  
11. **Logs** — Handle logs as continuous event streams, not static files.  
12. **Admin Processes** — Execute administrative tasks (e.g., database migrations) as separate one-time processes.

> Adhering to these principles enables creation of **scalable, maintainable, cloud-ready microservices.**

---
