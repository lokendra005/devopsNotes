# Docker Fundamentals on AWS EC2

## Establishing Connection to AWS EC2 Instance

Once an EC2 instance is provisioned, establishing an SSH connection is required.

### Connection Procedure:

1. Access the AWS console → navigate to your instance → select **Connect**.
2. Select **SSH Client** option.
3. Copy the provided SSH command (includes public DNS and key reference).
4. Navigate to your local directory containing the `.pem` file:

   ```bash
   cd /path/to/your/pem-file
   ```
5. Execute the SSH command:

   ```bash
   ssh -i your-key.pem ubuntu@ec2-xx-xx-xx-xx.compute.amazonaws.com
   ```
6. Your terminal session is now connected to the Ubuntu instance on EC2.

---

## Creating Your First Docker Container (hello-world)

To instantiate a container:

```bash
docker run hello-world
```

If Docker isn't installed, an error message will appear.
Once installed, executing this command retrieves the image and spawns a container.

Sample output:

```
Unable to find image 'hello-world:latest' locally
...
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

This output demonstrates Docker's internal operation.

---

## Interpreting Docker Output

### Docker Run Creates New Containers

Each time you execute:

```bash
docker run <image-name>
```

Docker instantiates a **fresh container** from the specified image.

---

## Understanding Docker Images

* Containers are **invariably spawned from images**.
* Images serve as templates or blueprints.
* Conceptual comparison:
  **Image = Class definition**, **Container = Object instance**.
* Images exist in two forms:

  * **Local** (previously downloaded)
  * **Remote** (available on Docker Hub)

When an image isn't found locally:

```
Unable to find image locally...
Pulling from library...
```

This indicates Docker retrieved the image from Docker Hub.

---

## Container Characteristics

* Containers function as **resource-efficient virtualized environments**.
* Containers are always derived from images.
* Each container operates in isolation with its own filesystem and process space.
* They utilize the host OS kernel (enabling efficiency).

---

## Docker Client and Docker Daemon Architecture

When executing Docker commands:

### Docker Client

* The command-line interface (`docker`) you interact with.
* Transmits commands to the Docker Daemon.

### Docker Daemon

* Operates as a background service.
* Handles:

  * Image retrieval
  * Container creation
  * Container execution
  * Container lifecycle management

Example output:

```
The Docker client contacted the Docker daemon.
The Docker daemon pulled the image...
The Docker daemon created a container...
```

---

## Linux Daemons and Background Services

Linux background services are called **daemons**.

To inspect background services:

```bash
systemctl status
```

To check Docker daemon status:

```bash
systemctl status docker
```

---

## Docker Installation Components

Docker installation provides two essential components:

1. **Docker client** → Command-line interface
2. **Docker daemon** → Background service engine

To verify versions:

```bash
docker version
```

---

## Accessing Container Interiors

You can launch a container and access its terminal:

```bash
docker run -it ubuntu bash
```

### Flag Explanations:

* `-i` → enables interactive mode
* `-t` → allocates a pseudo-terminal (tty)
* `ubuntu` → specifies the base image
* `bash` → executes bash shell within the container

### Example:

Before entering container:

```
root@ip-172-31-32-238:/home/ubuntu
```

After entering container:

```
root@f21106bca534:/#
```

The hostname change indicates you're inside the **container** (the ID shown is the container identifier).

---

## Process Isolation in Containers

Within the container, execute:

```bash
ps -ef
```

This displays **only processes running inside that container** due to isolated process namespaces.

---

## Docker Operation Flow Summary

1. Execute command:

   ```bash
   docker run hello-world
   ```
2. **Client** transmits request to **Daemon**.
3. Daemon verifies local image availability.
4. If absent → retrieves from Docker Hub.
5. Daemon creates container from the image.
6. Daemon executes the container.
7. Output returns to Client → displayed in terminal.

---

## Key Concepts Summary

* Images = templates/blueprints
* Containers = running instances
* docker run = instantiate new container
* Docker client vs Docker daemon distinction
* Daemons = Linux background services
* Container access via `docker run -it ubuntu bash`
* Containers maintain isolated process spaces (`ps -ef`)

---
