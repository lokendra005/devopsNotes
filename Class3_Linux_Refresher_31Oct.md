# CI/CD Pipelines, Testing Strategies, and Deployment Automation

## CI/CD Overview

**CI/CD** encompasses:
- **CI – Continuous Integration**
- **CD – Continuous Delivery** or **Continuous Deployment**

These **DevOps methodologies** streamline **build, test, and deployment** workflows, enabling rapid and dependable software releases.

---

## Continuous Integration (CI)

### Core Concept
Continuous Integration involves **regularly combining code contributions** from multiple developers into a shared codebase (such as GitHub or GitLab), followed by **automated compilation and validation**.

### Objectives
- Identify defects during early development stages  
- Verify code compatibility across modules  
- Eliminate manual build and test repetition  
- Preserve uniform code standards

### Standard CI Workflow Steps
1. **Code Submission:** Developers commit code changes to version control.  
2. **Code Retrieval & Dependency Setup:** The CI platform (e.g., Jenkins, GitLab CI, GitHub Actions) clones the repository and installs required dependencies.  
3. **Compilation:** Source code is transformed into executable packages.  
4. **Code Quality Checks:** Analyze code style and potential security issues.  
5. **Unit Test Execution:** Verify individual components function correctly.  
6. **SAST (Static Application Security Testing):** Examine source code for security weaknesses.  
7. **SCA (Software Composition Analysis):** Audit dependencies for known vulnerabilities.  
8. **Container Creation:** Bundle the application into a Docker image.  
9. **Artifact Storage:** Archive the image or build output (e.g., in JFrog Artifactory, Nexus, or AWS ECR).

> **CI Objective:** Catch and resolve problems early, preventing issues from reaching staging or production environments.

---

## Continuous Delivery (CD)

### Core Concept
Continuous Delivery guarantees that the **application remains production-ready at all times** — all staging deployments are **fully automated** and validated.

> **Note:** "Continuous Delivery" pauses before *automatic* production deployment — final authorization typically requires human intervention.

### CD Workflow Steps
1. **Artifact Retrieval:** Download the build from the artifact repository.  
2. **SIT (System Integration Testing) Deployment:**  
   - All components are combined and validated together.  
   - Confirms proper communication between system parts.  
3. **Performance Validation:**  
   - Assess application speed, scalability, and reliability.  
4. **Security Validation:**  
   - Execute **DAST (Dynamic Application Security Testing)** against the deployed environment.  
   - Verify the running application for security flaws.  
5. **Authorization:**  
   - Following successful validation, the release receives manual approval for production deployment.

---

## Continuous Deployment

**Continuous Deployment** extends **Continuous Delivery** —  
every code modification that successfully completes all validation stages is **automatically promoted to production**, bypassing manual approval.

### Benefits
- Extremely rapid release cycles  
- Fewer manual intervention errors  
- Immediate feedback and automated rollback capabilities  
- Complete pipeline automation

> Common tools: Jenkins, ArgoCD, Spinnaker, GitHub Actions, GitLab CI/CD, CircleCI

---

## CI/CD Pipeline Architecture

Below is a simplified representation of a typical CI/CD workflow:

      ┌──────────────────────────────────────────────────────┐
      │                    Source Code                       │
      │          (GitHub / GitLab / Bitbucket)                │
      └──────────────────────────────────────────────────────┘
                            │
                            ▼
               ┌──────────────────────────┐
               │ Continuous Integration   │
               │  • Build                 │
               │  • Unit Testing          │
               │  • Linting & SAST        │
               │  • Docker Image Build    │
               │  • Push to Artifact Repo │
               └──────────────────────────┘
                            │
                            ▼
               ┌──────────────────────────┐
               │ Continuous Delivery      │
               │  • Deploy to SIT         │
               │  • Integration Testing   │
               │  • Performance Testing   │
               │  • Security (DAST, SCA)  │
               └──────────────────────────┘
                            │
                            ▼
               ┌──────────────────────────┐
               │ Continuous Deployment    │
               │  • Automated Production  │
               │    Release (Blue-Green)  │
               │  • Monitoring & Feedback │
               └──────────────────────────┘


---

## Testing Categories in CI/CD

| **Test Type** | **Purpose** | **Tools / Examples** |
|----------------|-------------|-----------------------|
| **Unit Testing** | Validates individual functions or methods. Uses mocks to isolate components. | JUnit, pytest, Mockito |
| **Integration Testing (SIT)** | Confirms different modules interact correctly. | Postman, REST Assured |
| **System Testing** | Tests the complete system end-to-end. | Selenium, Cypress |
| **Performance Testing** | Ensures application handles expected load. | JMeter, Locust |
| **Security Testing** | Detects vulnerabilities in code and runtime. | OWASP ZAP, Burp Suite |
| **SAST (Static App Security Testing)** | Scans source code for vulnerabilities before execution. | SonarQube, Checkmarx |
| **DAST (Dynamic App Security Testing)** | Tests a running application for vulnerabilities. | OWASP ZAP |
| **SCA (Software Composition Analysis)** | Checks for vulnerabilities in open-source libraries. | JFrog Xray, Black Duck |

---

## Unit Testing and Mocking Strategies

### Unit Testing Fundamentals
Unit testing validates **isolated code units (functions, classes, or modules)** independently.

### Mocking Concepts
When a function depends on external modules or APIs, we can **simulate** those dependencies to focus testing on the target function.

Example:
- Function `F2M2()` relies on another function `F3M2()`.  
  While testing `F2M2`, we assume `F3M2` operates correctly.  
  This technique is called **mocking**.

### Mocking Frameworks
- **Mockito (Java)**  
- **unittest.mock (Python)**  
- **Sinon.js (JavaScript)**  

> Mocking enables isolated unit testing and ensures faster, more reliable test execution.

---

# Linux Operating System Fundamentals

## Historical Context
| Year | OS / Event | Significance |
|------|-------------|--------------|
| **1969–1990** | UNIX | Developed at Bell Labs; foundation of modern OS design. |
| **1985–1995** | Microsoft Windows | GUI-based OS; became dominant in desktop systems. |
| **1991** | Linux | Created by Linus Torvalds; open-source UNIX-like OS. |

> Today, over **90% of production servers** run on Linux.

---

## Linux Overview

Linux is an **open-source, UNIX-like operating system kernel**.  
It serves as an **interface between hardware and software**, managing system resources.

### Kernel Responsibilities
- Manage **CPU** scheduling  
- Manage **Memory and Storage**  
- Manage **Input/Output devices**  
- Handle **Security and Authentication**

### Linux Kernel Architectures
- **Monolithic Kernel:** All system services run in kernel space.  
- **Microkernel:** Minimal kernel with system services running in user space.

---

## Essential Linux Components
| Component | Function |
|------------|-------------|
| **Shell** | Command-line interface (e.g., Bash, Zsh). |
| **File System** | Organizes files hierarchically under `/`. |
| **Process Management** | Handles running applications and daemons. |
| **User Management** | Controls users, groups, and permissions. |

---

# AWS IP Address Types

AWS provides **three primary IP address categories** for EC2 instances:

| Type | Description |
|------|--------------|
| **Private IP** | Used within the VPC; remains attached to the instance. |
| **Public IP** | Changes each time the instance restarts unless it's elastic. |
| **Elastic IP (EIP)** | Static public IP that can be reattached to any instance. |

> Private IPs enable internal communication between EC2s inside a VPC, while public and elastic IPs are used for external access.

---
