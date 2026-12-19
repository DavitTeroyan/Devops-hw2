# Homework #2 — Answers

## Part 1 — Ansible

### Idempotency
Idempotency means running the playbook many times gives the same result as running it once — so we can safely re-run it anytime without breaking or duplicating anything. The second run shows `changed=0`, which proves the servers already match the desired state.

![idempotency](screenshots/idempotency.png)

---

## Part 2 — Docker hands-on

### 1. `docker version`
Shows client and server (daemon) versions — proves Docker is installed and running.

![docker version](screenshots/docker-1.png)

### 2. `docker run hello-world`
Pulls the test image and runs a container that prints a message and exits.

![hello-world](screenshots/docker-2.png)

### 3–6. `docker pull nginx`, `docker images`, `docker run -d ...`, `docker ps`
- `docker pull nginx` — downloads the nginx image from Docker Hub without running it.
- `docker images` — lists images stored locally.
- `docker run -d --name myweb -p 8080:80 nginx` — runs nginx in background (`-d`), names it `myweb`, maps host port 8080 → container port 80.
- `docker ps` — lists running containers.

![pull, images, run, ps](screenshots/docker-3.png)

### 7. `curl localhost:8080`
Sends an HTTP request to the container through the mapped port — returns the nginx welcome page.

![curl](screenshots/docker-4.png)

### 8–9. `docker stop myweb && docker ps -a`, `docker rm myweb && docker rmi nginx`
- `docker stop myweb` stops the container; `docker ps -a` shows all containers, including stopped ones.
- `docker rm myweb` deletes the container; `docker rmi nginx` deletes the nginx image.

![stop, rm, rmi](screenshots/docker-5.png)

---

## Part 3 — Theory

### 1. Image vs Container
An **image** is a read-only template (filesystem layers + metadata) with everything an app needs. A **container** is a running instance of an image, with its own writable layer and isolated processes. One image can start many containers.

### 2. OCI
**OCI** (Open Container Initiative) is an open standard for containers, so different tools are compatible.
- **Image spec** — how an image is packaged (layers, manifest, config).
- **Runtime spec** — how to run a container from an unpacked image (filesystem bundle + `config.json`).

### 3. Container runtime: high-level vs low-level
A **container runtime** is software that runs containers.
- **Low-level** (runc) talks directly to the Linux kernel (namespaces, cgroups) to create the container.
- **High-level** (containerd, CRI-O) manages the full lifecycle — pulling images, storage, networking — and calls runc to actually start containers.

### 4. CRI
**CRI** (Container Runtime Interface) is a standard API between Kubernetes (kubelet) and container runtimes. Kubernetes needs it so it can work with any runtime (containerd, CRI-O) without special code for each one.

### 5. dockerd vs containerd
**dockerd** is the Docker daemon: it serves the Docker API/CLI, builds images, manages networks and volumes. It delegates running containers to **containerd**, which manages images and the container lifecycle and calls **runc** to start them.

`docker CLI → dockerd → containerd → runc → container`

### 6. Why Kubernetes 1.24 "removed Docker"
Docker doesn't implement CRI, so Kubernetes used an adapter called **dockershim**. In 1.24 dockershim was removed, and Kubernetes now talks directly to CRI runtimes like containerd. Docker images still work because they follow the **OCI image spec**, so any OCI-compatible runtime can run them.

### 7. ⭐ Bonus: Windows container on a Linux host?
**No.** Containers share the host's **kernel** and don't have their own. A Windows container needs Windows kernel APIs, which Linux doesn't have. (The opposite works on Windows only through a Linux VM, e.g. WSL2 / Hyper-V.)
