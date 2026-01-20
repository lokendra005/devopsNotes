# Docker Image Construction and Dockerfile Guide

## 1. Docker Image Fundamentals

A Docker image is an **immutable, layered template** for generating containers.
When executing an image using:

```bash
docker run <image-name>
```

Docker generates a **container**, which represents the executable instance of that image.

Key concepts:

* Images consist of multiple layers.
* Each Dockerfile instruction generates a new layer.
* Containers append a thin **writable layer** atop the image.

---

## 2. Dockerfile Overview

A **Dockerfile** is a plain text file containing **directives** that instruct Docker on image construction.

---

## 3. FROM Directive

### Purpose

`FROM` specifies the **base image** serving as the foundation for your custom image.

### Requirements:

* Required. Every valid Dockerfile must begin with `FROM`.
* Exception: `ARG` may precede it (seldom necessary).
* **Multiple FROM** directives allowed in one Dockerfile (for multi-stage builds).

### Example:

```dockerfile
FROM ubuntu:latest
```

### Why Base Image Selection Matters

Because it provides your image with:

* Operating system environment
* System tools
* Base dependencies

### Recommendations:

* Prefer minimal base images (slim, alpine variants).
* Specify versions explicitly (avoid ubuntu:latest).

---

## 4. Building Images from Dockerfile

### Syntax 1 – Custom Dockerfile Name:

```bash
docker build -t imagename -f MyDockerfile .
```

### Syntax 2 – Standard `Dockerfile` Name:

```bash
docker build -t imagename .
```

### Important Notes:

* Image name **must be lowercase**.
* `-t` specifies **tag**, which becomes your image name.
* The final `.` represents **build context**.

---

## 5. Internal Docker Build Process

When executing:

```bash
docker build -t myimage .
```

Docker follows these steps:

1. Parses **Dockerfile**.
2. Retrieves required **base image** from Docker Hub (unless cached).
3. Processes instructions **sequentially**.
4. Generates a new **layer** for each instruction.
5. Merges all layers into final image.

Images reside in Docker's internal directory:

```bash
/var/lib/docker
```

---

## 6. Docker Instructions: Build Time vs Runtime

Docker directives execute in two distinct phases:

### Phase 1: During **Image Build**

Directives such as:

* FROM
* RUN
* COPY
* ADD
* ENV
* WORKDIR

These establish the image structure.

### Phase 2: During **Container Creation / Execution**

Directives such as:

* CMD
* ENTRYPOINT

These determine container behavior after startup.

Understanding this distinction is essential because **runtime commands cannot execute during build and vice versa**.

---

## 7. RUN Directive

**Executes during build phase.**

Runs commands within the image during construction.

Examples:

```dockerfile
RUN apt-get update && apt-get install -y curl
RUN pip install flask
```

Best practices:

* Merge commands to minimize layers.
* Remove cache to reduce image size:

```dockerfile
RUN apt-get update && apt-get install -y curl && \
    rm -rf /var/lib/apt/lists/*
```

---

## 8. CMD Directive

CMD specifies the **default executable** that launches when a container starts.

### Examples:

```dockerfile
CMD ["python", "app.py"]
```

### Important Rules:

* Only **one CMD** takes effect — the last CMD supersedes previous ones.
* CMD **can be overridden** when user executes:

```bash
docker run myimage ls
```

Here `ls` replaces the CMD.

**Note:** CMD serves as the default instruction for container startup.

---

## 9. ENTRYPOINT Directive

ENTRYPOINT defines the **primary executable** that resists easy override.

```dockerfile
ENTRYPOINT ["python", "app.py"]
```

This always executes, even if user supplies arguments.

### ENTRYPOINT vs CMD:

* ENTRYPOINT remains fixed.
* CMD provides optional default arguments.

---

## 10. ENTRYPOINT + CMD Combination (Critical Concept)

Example:

```dockerfile
ENTRYPOINT ["echo"]
CMD ["Hello World"]
```

Execute container:

```bash
docker run myimage
```

Output:

```
Hello World
```

Override CMD:

```bash
docker run myimage Goodbye
```

Output:

```
Goodbye
```

---

## 11. COPY vs ADD Comparison

| Feature             | COPY             | ADD                |
| ------------------- | ---------------- | ------------------ |
| Copy local files    | Yes              | Yes                |
| Copy from URL       | No               | Yes                |
| Auto-extract tar.gz | No               | Yes                |
| Recommended for     | Normal file copy | Special cases only |

### COPY Example:

```dockerfile
COPY requirements.txt /app/
COPY . /app
```

### ADD Example:

```dockerfile
ADD https://example.com/file.tar.gz /tmp/
ADD app.tar.gz /app/
```

Best practice:

* **Prefer COPY** unless URL download or tar extraction is specifically required.

**Note:** COPY is predictable, ADD includes additional features.

---

## 12. Practical Command Examples

```bash
sudo su
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

git clone https://github.com/vilasvarghesescaler/docker-k8s/

cd docker-k8s/dockerfiles
cat Dockerfile    # Shows: FROM ubuntu:latest

docker build -t myfrom .
docker images
docker run -it myfrom
docker build -t myrun -f 2.Runfile .
docker images
```

---

## 13. Complete Dockerfile Example Analysis

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
ENTRYPOINT ["python"]
CMD ["app.py"]
```

Explanation:

* Base image is lightweight.
* Dependencies installed early for caching efficiency.
* ENTRYPOINT always executes python.
* CMD supplies "app.py" as default argument.

---

## 14. Image Inspection Techniques

### View Layer History:

```bash
docker history <image>
```

### Inspect Image Metadata:

```bash
docker inspect <image>
```

### Scan for Vulnerabilities:

```bash
docker scan <image>
```

---

## 15. Core Concepts Summary

1. **FROM** → Defines base image. Required.
2. **RUN** → Executes commands during build (package installation, etc.).
3. **COPY/ADD** → Transfers files into image.
4. **CMD** → Default runtime command (overrideable).
5. **ENTRYPOINT** → Primary executable (difficult to override).
6. **ENTRYPOINT + CMD** → ENTRYPOINT is command, CMD provides arguments.
7. **docker build** → Constructs the image.
8. **docker run** → Creates and executes container.

---
