# Virtualization Architectures and Docker Fundamentals

## 1. Bare Metal Architecture

![Bare Metal Architecture Diagram](image-1.png)

### Explanation

Bare metal deployment means applications execute **directly on physical hardware**, without any virtualization abstraction.

### Architecture Layers

1. **Hardware** — CPU, RAM, Disk, I/O devices
2. **Kernel** — OS core: manages scheduling, memory, device drivers
3. **Libraries (lib)** — Shared code modules
4. **Binaries (bin)** — Essential OS executables
5. **Application (app)** — End-user program

### Key Characteristics

There is **no Hypervisor**, no Virtualization layer.
Maximum performance.
However, **only one operating system** can execute simultaneously.

---

## 2. Hypervisor-Based Virtualization

![Hypervisor-Based Virtualization Diagram](image-2.png)

---

## What is a Hypervisor?

A **Hypervisor** is specialized software that enables creation and execution of **multiple Virtual Machines** (VMs) on one physical server.

### Simple Explanation:

> Software that partitions hardware resources to create independent virtual computer systems.

---

## Hypervisor Categories

### Type-1 Hypervisor (Bare Metal Hypervisor)

* Installed directly on hardware
* No underlying OS required
* Highest efficiency
* Examples:
* VMware ESXi
* Microsoft Hyper-V
* Xen

### Type-2 Hypervisor (Hosted Hypervisor)

* Operates above the host OS
* Installed as an application
* Examples:
* VirtualBox
* VMware Workstation

---

## How Hypervisors Manage Virtual Machines

Each virtual machine possesses:

* Virtual CPU
* Virtual RAM
* Virtual Disk
* Virtual Network
* **Its own Operating System**
* **Its own Kernel**

Implication:
**A single physical machine can simultaneously run Windows, Linux, and Ubuntu.**

---

## Why Virtual Machines Are Resource-Intensive

Because **each VM initializes its own complete operating system** → This involves:

* BIOS
* MBR
* Boot Loader
* Kernel
* INIT
* Processes

**Each VM executes all these steps independently.**

---

## 3. VM Boot Process (Detailed Breakdown)

![VM Boot Process Diagram](image-3.png)

This diagram illustrates that each VM's boot sequence mirrors a physical computer's boot process exactly.

---

## Step-by-Step Boot Sequence

### 1. BIOS (Basic Input Output System)

* First component that executes on system power-on
* Conducts hardware diagnostics
* Chooses boot device

Examples: Hard disk / USB drive / CD-ROM.

---

### 2. MBR (Master Boot Record)

* Initial 512 bytes of the storage device
* Contains:
  * Partition table
  * Installed Operating Systems information
  * Boot instructions for OS selection

---

### 3. Bootloader

Handles operating system loading.

Examples:

* **GRUB** (Linux)
* **Windows Boot Manager**

VM images utilize their own dedicated bootloader.

---

### 4. Kernel Initialization

* Kernel = Operating System core engine
* Manages:

  * Process Scheduling
  * System Calls
  * Memory Management
  * Input–Output Operations
  * Hardware Communication

---

### 5. INIT Process

* First process launched in user space
* Initializes all OS services
* Examples:
* `systemd`
* `init`

---

### 6. Running Processes

* Operating system services
* Applications
* Background tasks

---

## Summary — Why This Is Resource-Intensive

Because EVERY VM repeats ALL of these initialization steps independently.

**Multiple VMs → Multiple complete OS boot sequences → Performance overhead and resource consumption.**

---

## 4. Docker vs VM Boot Process Comparison

![Docker vs VM Boot Process Comparison](image-3.png)

---

## How Docker Operates Differently

Docker **DOES NOT INCLUDE**:

* BIOS
* MBR
* Bootloader
* Kernel (does not bundle its own kernel)
* Full Operating System

### Docker Leverages **Host OS Kernel** Directly

Therefore, container initialization follows:

```
Hardware → Host OS Kernel → Docker Engine → Containers
```

---

## Docker Container Initialization

When executing:

```bash
docker run nginx
```

Docker performs:

1. Utilizes existing kernel
2. Establishes isolated filesystem
3. Attaches libraries + binaries
4. Launches application process immediately

### Startup Duration: **Milliseconds**

**No boot sequence. No separate OS. No kernel overhead.**

---

## 5. Why Docker Is Lightweight

Reasons:

* No OS boot process
* No separate kernel
* Single kernel shared across all containers
* Only application + required dependencies
* Instantaneous startup
* Minimal image sizes

---

## 6. Docker Run Execution Flow

![Docker Run Flow Diagram](image-4.png)

## Detailed Flow Explanation

### Step 1: User Execution

```bash
docker run <image-name>
```

### Step 2: Docker Client → Docker Daemon

Client transmits instruction to Docker Engine.

### Step 3: Docker Verifies Local Image

If image present → utilize it
Otherwise → retrieve from Docker Hub

### Step 4: Download Image Layers

Images consist of multiple layers based on Union File System.

### Step 5: Docker Instantiates Container

Container encompasses:

* Isolated filesystem
* Isolated network
* Isolated process namespace
* But SHARES kernel

### Step 6: Container Launches Immediately

No OS boot required.
Application starts instantly.

---

## 7. Docker System Architecture

![Docker Architecture Diagram](image-5.png)

## 1. Docker Client

Commands you execute:

* `docker build`
* `docker pull`
* `docker run`
* `docker ps`

Client communicates with Docker Daemon via REST API.

---

## 2. Docker Daemon (`dockerd`)

The **core engine** of Docker.

Handles:

* Image construction
* Container execution
* Container termination
* Image storage
* Network configuration
* Volume management

Daemon listens for commands and processes them.

---

## 3. Docker Host

Contains:

* **Images**
* **Containers**
* **Storage**
* **Networking**

---

## 4. Docker Registry (Docker Hub)

Used for retrieving/publishing images:

* Ubuntu
* Nginx
* Redis
* Node.js
* Custom user images

---

## How Images & Containers Interact

* **Image** = immutable template
* **Container** = image + execution environment
* Multiple containers can spawn from one image

---

## 8. Docker Installation

```bash
sudo su
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
docker run hello-world
```

---

## 9. Essential Docker Commands

### List Active Containers

```bash
docker ps
```

### List All Containers (Running + Stopped)

```bash
docker ps -a
```

---

## Running Nginx Container

Foreground execution:

```bash
docker run nginx
```

Background (detached) mode:

```bash
docker run -d nginx
```

---

## Find Container IP Address

```bash
docker container inspect <id>
```

---

## Access Running Container Shell

```bash
docker exec -it <id> bash
```

---

## Create and Access New Container

```bash
docker run -it ubuntu bash
```

---

## Resume Stopped Container

```bash
docker start <id>
docker exec -it <id> bash
```

---

## Docker Hub Authentication

```bash
docker login -u <username>
```

---

## Create Image from Container

```bash
docker commit -m "message" <container-id> <username>/<imagename>
```

Verify:

```bash
docker images
```

Publish:

```bash
docker push <username>/<imagename>
```

Remove:

```bash
docker rmi <image-id>
```

---
