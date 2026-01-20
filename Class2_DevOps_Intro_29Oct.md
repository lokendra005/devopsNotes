# DevOps Fundamentals and Practices

## Defining DevOps

DevOps represents a **combination of methodologies, cultural shifts, and technological solutions** that unify **application development (Dev)** and **infrastructure operations (Ops)**.  
The primary objective of DevOps is to **accelerate application delivery, improve efficiency, and enhance reliability**.

> **Core Definition:**  
> DevOps is both a cultural and technical evolution that promotes teamwork between development and operations teams to **construct, validate, and deploy software quickly and consistently**.

## The Value Proposition of DevOps

- Accelerated software delivery and update cycles  
- Ongoing enhancement through continuous feedback loops  
- Minimized service interruptions and improved system stability  
- Streamlined workflows through process automation  
- Enhanced cross-functional team cooperation  
- Rapid incident response and recovery  

## Fundamental DevOps Principles

1. **Team Collaboration & Open Communication** – Development and operations teams unite their efforts.  
2. **Process Automation** – CI/CD workflows automate validation, deployment, and observability.  
3. **Continuous Integration (CI)** – Developers integrate code regularly with automated testing.  
4. **Continuous Delivery/Deployment (CD)** – Code modifications automatically flow to production.  
5. **Observability & Feedback Loops** – Live metrics maintain system wellness and user experience.  

---

# Software Development Life Cycle (SDLC)

## SDLC Stages

1. **Requirements Gathering**  
   - Collect and evaluate business objectives.  
   - Establish project boundaries and scope.  

2. **Architecture Design**  
   - Develop system structure and technical specifications.  

3. **Implementation (Coding)**  
   - Develop code following design specifications.  
   - Adhere to coding standards and best practices.  

4. **Quality Assurance**  
   - Execute unit, integration, and end-to-end tests.  
   - Verify software correctness and reliability.  

5. **Production Release**  
   - Launch validated applications to production.  
   - Implement zero-downtime strategies (e.g., **Blue-Green** or **Canary Deployment**).  

6. **Operations & Maintenance**  
   - Track system performance and health.  
   - Address issues and deploy patches.  

---

# DevOps Lifecycle (SDLC Integration)

| Stage | Purpose | Common Tools |
|-------|---------|--------------|
| **Plan** | Establish objectives, requirements, and project boundaries. | Jira, Trello |
| **Code** | Develop code and manage version control. | Git, GitHub, GitLab |
| **Build** | Transform source code into executable packages. | Maven, Gradle, Jenkins |
| **Test** | Verify code behavior and performance characteristics. | JUnit, Selenium |
| **Release** | Distribute builds across environments. | Jenkins, Spinnaker |
| **Deploy** | Launch to production with minimal disruption. | Kubernetes, Docker |
| **Operate** | Maintain smooth system operations. | Ansible, Chef, Puppet |
| **Monitor** | Collect metrics, logs, and user feedback. | Prometheus, Grafana, ELK |

---

# DevSecOps (Security Integration)

Security must be **woven into every phase** of the DevOps lifecycle.  
This approach is called **Shift-Left Security**, which means introducing security validation early in development to minimize costs and delays.

## Security Testing and Analysis Tools

- **SAST (Static Application Security Testing)**  
  - Analyzes source code for security weaknesses before runtime.  
  - Examples: SonarQube, Checkmarx  

- **DAST (Dynamic Application Security Testing)**  
  - Examines running applications for vulnerabilities.  
  - Examples: OWASP ZAP, Burp Suite  

- **SCA (Software Composition Analysis)**  
  - Identifies security issues and licensing problems in third-party components.  
  - Examples: JFrog Xray, Black Duck  

- **Code Linting**  
  - Maintains code quality standards and consistency (e.g., ESLint, Pylint).  

- **Container Image Scanning**  
  - Validates container images for known vulnerabilities prior to deployment.  

---

# Infrastructure as Code (IaC)

In modern DevOps practices, infrastructure is controlled through **version-controlled code** — referred to as **Infrastructure as Code (IaC)**.  
This enables teams to **specify, create, and maintain** infrastructure using declarative configuration files.

## Leading IaC Solutions

- **Terraform** – Orchestrates multi-cloud infrastructure through declarative configuration.  
- **AWS CloudFormation** – Native AWS infrastructure automation tool.  
- **Ansible / Chef / Puppet** – Configuration management and orchestration platforms.  
- **Boto3** – Python SDK for programmatic AWS service interaction.

---

# AWS VPC (Virtual Private Cloud)

## VPC Overview

A **Virtual Private Cloud (VPC)** represents a **logically isolated network segment** within AWS where you can provision AWS resources within a **protected and managed network space**.

## VPC Architecture Components

| Component | Function |
|-----------|----------|
| **VPC** | Your isolated virtual network within AWS. |
| **Subnet** | A network segment within your VPC. Each subnet can contain EC2 instances. |
| **Public Subnet** | Provides internet connectivity through an **Internet Gateway (IGW)**. |
| **Private Subnet** | Restricted from direct internet access (typically for databases, internal services). |
| **Internet Gateway (IGW)** | Enables public subnet resources to reach the internet. |
| **NAT Gateway** | Provides secure outbound internet access for private subnets. |
| **Route Table** | Determines traffic routing within and beyond the VPC. |
| **Security Groups** | Manages traffic at the **instance (VM)** level. |
| **Network ACLs (NACLs)** | Controls traffic at the **subnet** level. |

> **Layered Security Approach:**  
> - **Instance Layer:** Security Groups  
> - **Subnet Layer:** Network ACLs  
> - **VPC Layer:** Routing and network isolation  

---

# VPC Configuration Example

**Key Points:**
- Instances within the same VPC can communicate by default.  
- Public subnets route internet traffic through the IGW.  
- Private subnets access the internet via the NAT Gateway for outbound connections.  

---

# Build Artifacts and Deployment Approaches

## Artifact Storage

- Centralized repositories for build outputs (e.g., JAR files, Docker images).  
- **Examples:** JFrog Artifactory, Nexus Repository.  

## Deployment Patterns

- **Blue-Green Deployment:** Maintains two identical environments — one active (Blue), one standby (Green). Traffic switches after validation.  
- **Canary Deployment:** Incremental release to a limited user subset before full rollout.  
- **Rolling Deployment:** Updates instances sequentially to maintain service availability.  

---
