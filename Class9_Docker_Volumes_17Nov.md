# Docker Volume Management and Data Persistence

## 1. The Need for Docker Volumes

Containers are transient by design.
By default:

* A container includes a **read-only image**
* Plus a **temporary writable layer**
* When a container stops and is removed, the writable layer is eliminated

This means any data stored in paths such as:

```bash
/var/lib/mysql
/usr/share/nginx/html
/app/logs
```

is lost after container removal.

Example workflow:

```bash
docker run -it ubuntu bash
# install java
# mkdir test

docker stop <id>
docker start <id>
```

If you only stop and restart the container, the writable layer persists.
However, if the container is **removed**, the writable layer is destroyed.

To maintain data beyond container lifecycle, Docker provides **Volumes**.

---

## 2. Container Storage Mechanism

When launching a container:

* Docker utilizes image layers (read-only layers)
* Adds a **writable layer** on top
* Any file modifications within the container are stored in this writable layer

This writable layer is eliminated when the container is removed.

---

## 3. Data Persistence Clarification

> If we stop and start a container, do we lose data?
> No. The writable layer survives stop/start operations.
> Data loss occurs only when the container itself is **removed**.

Example:

```bash
docker stop <id>
docker start <id>
```

Data remains because the container object still exists.

But if executing:

```bash
docker rm <id>
```

The entire writable layer is deleted.

---

## 4. Docker Volume Definition

A Docker volume is a **specialized filesystem location managed by Docker**.
It exists **outside the container writable layer**, meaning:

* It persists even if containers are recreated
* It can be shared among multiple containers
* It is stored on the host at `/var/lib/docker/volumes`

---

## 5. Docker Volume Types

Docker supports **four volume categories**:

1. Anonymous Volumes
2. Named Volumes
3. Bind Mounts
4. tmpfs Mounts (memory-only)

---

## 6. Anonymous Volumes

Created automatically when mounting a directory without specifying a name.

Example:

```bash
docker run -d -v /data nginx
```

Characteristics:

* Random volume name generated (e.g., `d3c9248bc5a8f9301a6e`)
* Persists until container removal
* Suitable for temporary storage

List volumes:

```bash
docker volume ls
```

---

## 7. Named Volumes

These are explicitly created by users and managed by Docker.

Create a volume:

```bash
docker volume create scalervolume
```

Inspect:

```bash
docker volume inspect scalervolume
```

Use in container:

```bash
docker run -it -v scalervolume:/nov17 ubuntu bash
```

Data persists even after container deletion:

```bash
docker rm -f ubuntu_container
docker run -it -v scalervolume:/nov17 ubuntu bash
```

The directory `/nov17` retains all previous data.

Named volumes are commonly used for:

* Databases (MySQL, MongoDB)
* Upload directories
* Persistent application storage

---

## 8. Bind Mounts

> Bind mounts allow attaching any host directory into the container.
> This can be risky because critical system directories can also be mounted.

Bind mounts map a **host directory** directly into a container.

Format:

```bash
-v /host/path:/container/path
```

Example:

```bash
docker run -d \
  -v $(pwd)/website:/usr/share/nginx/html \
  -p 8080:80 \
  nginx
```

Characteristics:

* Host directory controls the data
* Immediate change reflection (useful for development)
* Potentially risky in production due to full host access

---

## 9. tmpfs Mounts (RAM Only)

tmpfs mounts store data **exclusively in RAM**.

Example:

```bash
docker run -d --tmpfs /cache nginx
```

Or:

```bash
docker run -d --mount type=tmpfs,target=/cache nginx
```

Characteristics:

* Data never written to disk
* Extremely fast access
* Data disappears on container stop
* Used for temporary files, sensitive data, caches

---

## 10. Volume Type Comparison

| Type       | Persistent | Storage Location                   | Use Case                      |
| ---------- | ---------- | ---------------------------------- | ----------------------------- |
| Anonymous  | Yes        | /var/lib/docker/volumes/...       | Temporary container storage   |
| Named      | Yes        | /var/lib/docker/volumes/<name>    | Databases, persistent storage |
| Bind Mount | Host path  | Host filesystem                    | Development, logs, configs    |
| tmpfs      | No         | RAM                                | Sensitive temp data, caching  |

---

## 11. Volume Storage Locations

All Docker-managed volumes are stored at:

```bash
/var/lib/docker/volumes/
```

Bind mounts reside on the host at the exact directory you specify.

---

## 12. Real-World Use Cases

### Named Volumes

* MySQL, PostgreSQL, MongoDB
* Redis
* Persistent upload directories
* Application-level storage

### Bind Mounts

* Development environments (hot reload)
* Host log directories
* Configuration injection
* SSL certificates

### tmpfs

* Session caches
* Temporary secrets
* High-speed operations

---

## 13. Volume Persistence Demonstration

You created a container, created directories, stopped and started it.

Example:

```bash
docker run -it ubuntu bash
mkdir test
cd test
echo "Hello" > test.txt
```

Stop:

```bash
docker stop <id>
```

Start:

```bash
docker start <id>
docker exec -it <id> bash
```

Data persists because the container is not removed.

Now attach a volume:

```bash
docker run -it -v scalervolume:/nov17 ubuntu bash
```

Anything written inside `/nov17` persists even if the container is removed.

---

## 14. Container-to-Container Real-Time Data Sharing

This demonstrates two containers reading/writing to the same mounted volume, enabling real-time file sharing.

This occurs when:

* Two containers mount the **same volume**
* Both use the same mount point

Example:

```bash
docker run -it -v scalervolume:/data ubuntu bash
docker run -it -v scalervolume:/data ubuntu bash
```

Both containers now access shared data.

---

## 15. Complete Examples for Each Volume Type

### 1. Anonymous Volume

```bash
docker run -d -v /data nginx
```

### 2. Named Volume

```bash
docker volume create mydb
docker run -d -v mydb:/var/lib/mysql mysql:8
```

### 3. Bind Mount

```bash
docker run -d -v $(pwd)/website:/usr/share/nginx/html -p 8080:80 nginx
```

### 4. tmpfs Mount

```bash
docker run -d --tmpfs /secret busybox sh -c "echo hi > /secret/msg && sleep 1000"
```

---

## 16. Core Concepts Summary

1. Containers are ephemeral because the writable layer is temporary.
2. Stopping a container does not remove data; removing it does.
3. Volumes store data outside the container lifecycle.
4. Four volume types exist: anonymous, named, bind mount, tmpfs.
5. Named volumes are optimal for production.
6. Bind mounts are optimal for development.
7. tmpfs is optimal for sensitive or temporary files.
8. Volumes are stored under `/var/lib/docker/volumes`.

---
