# Docker Security Hardening Guide

---

> **Authored by Rahul Chaubey**  
> Ex-AWS | Ex-Microsoft | Ex-Oracle  
> 2 Decades of Industry Experience | Cloud, DevOps & AI Architecture  
> YouTube: [Build Automate Architect](https://www.youtube.com/@BuildAutomateArchitect)  
> Brand: **Build Automate Architect**

---

## Preface

This document is the companion reference to the Docker Security live sessions delivered by **Rahul Chaubey** under the **Build Automate Architect** curriculum. It is designed to be the single source of truth a student needs — from foundational concepts to production-grade lab commands to interview preparation.

The philosophy behind every section mirrors the teaching philosophy of the sessions:

> **Context first → Concept second → Lab third**

You will never find a command without knowing why it exists, and you will never encounter a concept without a concrete, real-world reason to care about it.


---

## Table of Contents

- [Part 1 — Foundations of Container Security](#part-1--foundations-of-container-security)
- [Part 2 — Lab 1: Image Hardening](#part-2--lab-1-image-hardening)
- [Part 3 — Lab 2: Logging, Auditing & Runtime Detection](#part-3--lab-2-logging-auditing--runtime-detection)
- [Part 4 — Docker Security Tools Reference](#part-4--docker-security-tools-reference)
- [Part 5 — Interview Questions: Direct & Conceptual](#part-5--interview-questions-direct--conceptual)
- [Part 6 — Troubleshooting Questions](#part-6--troubleshooting-questions)
- [Part 7 — Scenario-Based Questions](#part-7--scenario-based-questions)
- [Appendix — Quick Reference Command Sheet](#appendix--quick-reference-command-sheet)

---

# Part 1 — Foundations of Container Security

## 1.1 Why Docker Security Matters

Containers changed the way we ship software. But faster shipping without secure packaging is just faster risk delivery. A container that runs as root, bakes secrets into its layers, and logs nothing is not a deployment unit — it is an open invitation.

The 2023 Sysdig Cloud-Native Security Report found that **87% of container images running in production had critical or high-severity vulnerabilities**. The root cause in most cases was not exotic zero-days — it was basic hygiene: bloated base images, root processes, hardcoded credentials.

> **Key Insight:** Security is not a feature you add at the end. It is a property of how you build, configure, and observe your containers from the first line of the Dockerfile.

---

## 1.2 The Attack Surface of a Container

Every Docker container has four distinct attack surfaces:

| Attack Surface | What Can Go Wrong |
|---|---|
| **Image layer** | CVE vulnerabilities in OS packages and application dependencies |
| **Build process** | Secrets accidentally baked into layers; unnecessarily installed tools |
| **Runtime configuration** | Root user, excess Linux capabilities, writable filesystem |
| **Host and network** | Docker socket exposure, container breakout, lateral movement |

---

## 1.3 The Mental Model

| Layer | Docker Equivalent |
|---|---|
| **Outer walls** (Image hardening) | Minimal base image, no unnecessary packages, non-root user, no secrets |
| **Gatehouse** (Runtime controls) | Read-only filesystem, dropped capabilities, seccomp profiles |
| **Logbook** (Logging) | Structured logs, log rotation, centralised syslog |
| **Guards** (Runtime detection) | Falco watching every system call — alerts in real time |

---

## 1.4 Security Layers Summary

- **Build-time security** — what goes into the image
- **Runtime security** — how the container runs
- **Observability security** — what gets recorded and where
- **Detection** — who raises the alarm when something goes wrong

---

# Part 2 — Lab 1: Image Hardening

## Context

Most Docker images are built the same way: start with a full OS, install everything, copy the code, run as root. This is fast to write and catastrophic to secure. In this lab we transform a deliberately broken Dockerfile into a production-ready image through eight concrete hardening steps.

> **Goal:** Reduce image size by 88%, cut vulnerabilities by 97%, eliminate secrets from the image, run as non-root user with a health check.

---

## Environment Setup

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Trivy
curl -sfL https://raw.githubusercontent.com/aquasecurity/trivy/main/contrib/install.sh | \
  sudo sh -s -- -b /usr/local/bin
trivy --version

# Install Docker Bench Security
cd ~
git clone https://github.com/docker/docker-bench-security.git

# Install Falco (used in Lab 2)
sudo rm -f /etc/apt/sources.list.d/falcosecurity.list
curl -fsSL https://falco.org/repo/falcosecurity-packages.asc | \
  sudo gpg --dearmor -o /usr/share/keyrings/falcosecurity.gpg
echo "deb [signed-by=/usr/share/keyrings/falcosecurity.gpg] https://download.falco.org/packages/deb stable main" | \
  sudo tee /etc/apt/sources.list.d/falcosecurity.list
sudo apt update && sudo apt install -y falco

# Add user to docker group
sudo usermod -aG docker $USER
newgrp docker && docker ps
```

---

## Step 1 — Create the Vulnerable Application

### Context and Concept

You cannot fix what you cannot see. The vulnerable Dockerfile below violates every security principle simultaneously so the contrast with the hardened version is impossible to miss.

```bash
mkdir -p ~/docker-security-lab/lab1-image-hardening
cd ~/docker-security-lab/lab1-image-hardening
```

**Create `app.py`:**

```bash
cat > app.py << 'EOF'
from flask import Flask
import os

app = Flask(__name__)

# BAD: hardcoded secrets
DATABASE_URL = "postgresql://admin:SuperSecret123@db:5432/mydb"
API_KEY      = "sk_live_abc123xyz789"

@app.route('/')
def hello():
    return f"Hello! Running as user: {os.getuid()}"

@app.route('/config')
def config():
    return {"database": DATABASE_URL, "api_key": API_KEY}

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
EOF
```

**Create `requirements.txt`:**

```bash
cat > requirements.txt << 'EOF'
Flask==2.3.0
EOF
```

**Create fake `.env` (simulating committed secrets):**

```bash
cat > .env << 'EOF'
DATABASE_URL=postgresql://admin:SuperSecret123@db:5432/mydb
API_KEY=sk_live_abc123xyz789
AWS_ACCESS_KEY=AKIAIOSFODNN7EXAMPLE
AWS_SECRET_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
EOF
```

**Create `Dockerfile.vulnerable`:**

```bash
cat > Dockerfile.vulnerable << 'EOF'
# WARNING: Intentionally insecure for learning
FROM ubuntu:20.04

RUN apt-get update && apt-get install -y \
    python3 python3-pip curl wget vim netcat nmap telnet git

COPY requirements.txt /app/
RUN pip3 install -r /app/requirements.txt

COPY app.py /app/
COPY .env /app/          # secrets in image — BAD

ENV DATABASE_URL="postgresql://admin:SuperSecret123@db:5432/mydb"
ENV API_KEY="sk_live_abc123xyz789"

WORKDIR /app
CMD ["python3", "app.py"]  # runs as root — BAD
EOF
```

---

## Step 2 — Build and Scan the Vulnerable Image

### Context and Concept

Scanning maps every installed package against the CVE database. Each finding has a CVE ID, severity rating, and fix version.

**Important:** Docker image layers are permanent. Even if you later run `RUN rm /app/.env`, the `.env` file still exists in the earlier layer and can be extracted by anyone with the image.

```bash
# Build
docker build -f Dockerfile.vulnerable -t myapp:vulnerable .
docker images myapp:vulnerable

# Scan
trivy image myapp:vulnerable
trivy image --severity HIGH,CRITICAL myapp:vulnerable | grep Total

# Prove secrets are in layers
docker history myapp:vulnerable --no-trunc | grep -i secret

docker save myapp:vulnerable -o vuln.tar
mkdir vuln-extract && tar -xf vuln.tar -C vuln-extract
grep -r "SuperSecret" vuln-extract/
grep -r "API_KEY" vuln-extract/
rm -rf vuln-extract vuln.tar

# Prove it runs as root
docker run -d -p 5000:5000 --name vuln-app myapp:vulnerable
docker exec vuln-app id
# uid=0(root) gid=0(root)  <- BAD

curl http://localhost:5000/config
# Returns secrets in plaintext  <- BAD

docker rm -f vuln-app
```

>  **Findings:** 500+ MB · runs as root · 200+ CVEs · secrets in layers and via API

---

## Step 3 — Multi-Stage Build

### Context and Concept

A multi-stage build uses two FROM statements:
- **Stage 1 (builder):** Has pip, compilers, build tools. Does the heavy work.
- **Stage 2 (runtime):** Starts fresh. Copies only the finished artifact.

The final image has **zero build tools**. No pip, no gcc, no compilers — nothing an attacker can repurpose.

```bash
cat > Dockerfile.multistage << 'EOF'
FROM python:3.11-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

FROM python:3.11-slim
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY app.py .
ENV PATH=/root/.local/bin:$PATH
CMD ["python", "app.py"]
EOF

docker build -f Dockerfile.multistage -t myapp:multistage .
docker images | grep myapp
trivy image --severity HIGH,CRITICAL myapp:multistage | grep Total
```

>  Expected: `myapp:multistage` ≈ **150 MB** — 70% smaller already

---

## Step 4 — Alpine Base Image

### Context and Concept

Alpine Linux is a security-oriented distro with a total footprint of ~5 MB. It uses `musl libc` and `busybox`. Fewer packages = fewer CVEs. It is the standard base for production Python containers.

```bash
cat > Dockerfile.alpine << 'EOF'
FROM python:3.11-alpine AS builder
WORKDIR /app
RUN apk add --no-cache gcc musl-dev
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

FROM python:3.11-alpine
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY app.py .
ENV PATH=/root/.local/bin:$PATH
CMD ["python", "app.py"]
EOF

docker build -f Dockerfile.alpine -t myapp:alpine .
docker images | grep myapp
```

>  Expected:
> ```
> myapp:vulnerable   ~500 MB
> myapp:multistage   ~150 MB
> myapp:alpine        ~60 MB
> ```

---

## Step 5 — Distroless (Maximum Security)

### Context and Concept

Distroless images (by Google) contain **only the language runtime and your app**. No shell. No package manager. No `ls`, `cat`, `bash`. An attacker who gets code execution has nothing interactive to work with.

```bash
cat > Dockerfile.distroless << 'EOF'
FROM python:3.11-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

FROM gcr.io/distroless/python3-debian11
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY app.py .
ENV PATH=/root/.local/bin:$PATH
ENV PYTHONPATH=/root/.local/lib/python3.11/site-packages
CMD ["app.py"]
EOF

docker build -f Dockerfile.distroless -t myapp:distroless .

# Key demo — prove there is no shell
docker run -it myapp:distroless sh
# Error: no such file or directory  <- correct, this is the feature
```

---

## Step 6 — Remove Hardcoded Secrets

### Context and Concept

A secret in a Docker image layer is **permanent**. Even if you rotate the credential and rebuild, the old image with the old key still exists everywhere it was ever pulled or cached.

**Correct model:** Secrets are injected at runtime. The image has zero knowledge of their values.

```bash
cat > app-secure.py << 'EOF'
from flask import Flask
import os

app = Flask(__name__)

DATABASE_URL = os.getenv('DATABASE_URL', 'not-configured')
API_KEY      = os.getenv('API_KEY', 'not-configured')

@app.route('/')
def hello():
    return f"Hello! Running as user: {os.getuid()}"

@app.route('/config')
def config():
    return {
        "database_configured": DATABASE_URL != 'not-configured',
        "api_key_configured":   API_KEY != 'not-configured'
    }

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
EOF

cat > Dockerfile.no-secrets << 'EOF'
FROM python:3.11-alpine AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

FROM python:3.11-alpine
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY app-secure.py app.py
ENV PATH=/root/.local/bin:$PATH
CMD ["python", "app.py"]
EOF

docker build -f Dockerfile.no-secrets -t myapp:no-secrets .

# Prove secrets are gone
docker history myapp:no-secrets --no-trunc | grep -i "secret\|api_key\|password"
# Nothing returned

docker save myapp:no-secrets -o check.tar
mkdir check-dir && tar -xf check.tar -C check-dir
grep -r "SuperSecret" check-dir/ || echo "Clean — no secrets found"
rm -rf check-dir check.tar

# Inject secrets at runtime (correct pattern)
docker run -d -p 5000:5000 \
  -e DATABASE_URL="postgresql://user:pass@db:5432/mydb" \
  -e API_KEY="sk_live_runtime_key" \
  --name nosecrets-app myapp:no-secrets

curl http://localhost:5000/config
# {"database_configured": true, "api_key_configured": true}  <- values never exposed

docker rm -f nosecrets-app
```

---

## Step 7 — Non-Root User + Health Check

### Context and Concept

Every container runs as `root` (uid=0) unless told otherwise. Root inside a container, combined with capabilities like `SYS_ADMIN`, can become host root. A Flask web server needs to read its files and bind to a port — **that is all**. Give it exactly that.

The **HEALTHCHECK** tells Docker and orchestrators whether the container is genuinely serving traffic — not just running.

```bash
cat > Dockerfile.secure << 'EOF'
FROM python:3.11-alpine AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user --no-cache-dir -r requirements.txt

FROM python:3.11-alpine

# Create non-root system user
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

WORKDIR /app
COPY --from=builder --chown=appuser:appgroup /root/.local /root/.local
COPY --chown=appuser:appgroup app-secure.py app.py

USER appuser
ENV PATH=/root/.local/bin:$PATH
EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -q --spider http://localhost:5000/ || exit 1

CMD ["python", "app.py"]
EOF

docker build -f Dockerfile.secure -t myapp:secure .
docker run -d -p 5000:5000 --name final-app myapp:secure
sleep 3

# Verify non-root
docker exec final-app id
# uid=100(appuser) gid=101(appgroup)  <- correct

docker inspect final-app --format='{{.State.Health.Status}}'
# healthy

# Tag for Lab 2
docker tag myapp:secure myapp:runtime-test

docker rm -f final-app
```

---

## Step 8 — Final Comparison Scan

```bash
echo "=== Vulnerable ==="
trivy image --severity HIGH,CRITICAL --quiet myapp:vulnerable 2>/dev/null | grep Total

echo "=== Multi-stage ==="
trivy image --severity HIGH,CRITICAL --quiet myapp:multistage 2>/dev/null | grep Total

echo "=== Alpine ==="
trivy image --severity HIGH,CRITICAL --quiet myapp:alpine 2>/dev/null | grep Total

echo "=== Secure ==="
trivy image --severity HIGH,CRITICAL --quiet myapp:secure 2>/dev/null | grep Total

docker images | grep myapp
```

**Before vs After:**

| Metric | Vulnerable | Secure | Improvement |
|---|---|---|---|
| Image Size | ~500 MB | ~60 MB | **88% smaller** |
| Vulnerabilities (H/C) | 200+ | <5 | **97% reduction** |
| Base Image | ubuntu:20.04 | python:3.11-alpine | Minimal OS |
| Runs as Root | Yes (uid=0) | No (appuser) | Fixed |
| Secrets in Image | Yes | No | Fixed |
| Unnecessary Tools | vim, nmap, netcat | None | Removed |
| Multi-stage Build | No | Yes | Applied |
| Health Check | No | Yes | Added |

---

## Step 9 — Docker Bench Security

### Context and Concept

Trivy scans image packages for CVEs. Docker Bench audits the **Docker host configuration** against the CIS Docker Benchmark — ~100 checks covering daemon settings, TLS, container user, memory limits, and more.

```bash
cd ~/docker-bench-security
sudo sh docker-bench-security.sh 2>/dev/null | tee bench-results.txt
grep -E "WARN|PASS" bench-results.txt | grep -i "user\|root\|privilege" | head -20

# Compare
docker run -d --name test-vuln myapp:vulnerable
docker inspect test-vuln --format='User: {{.Config.User}}'
# User:  (empty = root)  <- FAIL

docker run -d --name test-secure myapp:secure
docker inspect test-secure --format='User: {{.Config.User}}'
# User: appuser  <- PASS

docker rm -f test-vuln test-secure
```

---

# Part 3 — Lab 2: Logging, Auditing & Runtime Detection

## Context

Building secure images (Lab 1) means attackers have less to work with. But we also need to know when something happens. This lab adds three observability layers.

| Layer | Tool | Purpose |
|---|---|---|
| Application logs | Docker log drivers | Captures what the container says |
| Host audit trail | auditd | Records who touched Docker at kernel level |
| Real-time detection | Falco (eBPF) | Fires alerts the instant suspicious behaviour occurs |

---

## Step 1 — JSON File Log Driver

### Context and Concept

Container logging is entirely a **host concern**. The container writes to stdout/stderr. Docker's engine intercepts that stream and routes it to the configured log driver. The container has zero awareness of where its output goes.

**Log files are stored at:**
```
/var/lib/docker/containers/<container-id>/<container-id>-json.log
```

Each line is a JSON object with three fields: `log` (content), `stream` (stdout/stderr), `time` (UTC).

Without size limits, a single noisy container can fill the host disk — a classic denial-of-service vector.

**Where to configure the log driver:**

| Where | How | Scope |
|---|---|---|
| `daemon.json` | `"log-driver": "json-file"` | All containers on host |
| `docker run` | `--log-driver json-file` | This container only |
| `docker-compose.yml` | `logging: driver: json-file` | That service only |

```bash
cd ~/docker-security-lab
mkdir lab2-logging-monitoring && cd lab2-logging-monitoring

docker run -d \
  --name app-json-logs \
  --log-driver json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  --log-opt labels=env,version \
  --label env=production \
  --label version=1.0 \
  myapp:runtime-test

docker logs app-json-logs

CONTAINER_ID=$(docker inspect app-json-logs -f '{{.Id}}')
sudo ls -lh /var/lib/docker/containers/${CONTAINER_ID}/
sudo cat /var/lib/docker/containers/${CONTAINER_ID}/${CONTAINER_ID}-json.log | head -5

docker rm -f app-json-logs
```

>  **Security concern:** `docker rm` deletes the container AND its log file. An attacker who removes the container destroys the evidence.

---

## Step 2 — Syslog Driver (Centralised Logging)

### Context and Concept

Syslog ships logs **outside the container** the moment they are written — to a server the container cannot access or delete. This is the first step toward tamper-resistant logging.

```bash
docker run -d \
  --name syslog-server \
  -p 514:514/udp \
  -v /tmp/syslog:/var/log \
  pbertera/syslogserver

docker run -d \
  --name app-syslog \
  --log-driver syslog \
  --log-opt syslog-address=udp://localhost:514 \
  --log-opt tag="{{.Name}}/{{.ID}}" \
  myapp:runtime-test

curl http://localhost:5000/ 2>/dev/null
sleep 2
docker exec syslog-server tail -20 /var/log/messages

docker rm -f app-syslog syslog-server
```

---

## Step 3 — Daemon-Wide Log Defaults

```bash
sudo tee /etc/docker/daemon.json > /dev/null << 'EOF'
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
EOF

sudo systemctl restart docker
docker info | grep -A3 "Logging Driver"
```

>  `systemctl restart docker` stops all running containers. Use `--live-restore` in `daemon.json` in production.

---

## Step 4 — auditd: Kernel-Level Audit Trail

### Context and Concept

`auditd` is the Linux kernel's audit subsystem. It watches system calls and file access events at the kernel level — completely independent of Docker. Even if an attacker gains root inside a container and destroys application logs, `auditd` has already recorded the system calls on the host.

>  **Key Fact:** The Docker socket `/var/run/docker.sock` is effectively root. Anyone who writes to it can start a privileged container and escape to the host. Auditing it tells you exactly who touched it and when.

```bash
sudo apt-get install -y auditd audispd-plugins
sudo systemctl start auditd && sudo systemctl enable auditd
sudo systemctl is-active auditd
# Expected: active

sudo tee /etc/audit/rules.d/docker.rules > /dev/null << 'EOF'
-w /usr/bin/docker      -p rwxa -k docker
-w /var/run/docker.sock -p rwxa -k docker
-w /etc/docker          -p rwxa -k docker
-w /var/lib/docker      -p rwxa -k docker
-w /usr/bin/containerd  -p rwxa -k docker
-w /usr/bin/runc        -p rwxa -k docker
EOF

sudo augenrules --load
sudo auditctl -l | grep docker

# Generate events
docker run -d --name audit-test nginx
sleep 2
docker stop audit-test && docker rm audit-test

# Search audit logs
sudo ausearch -k docker -ts today
sudo aureport -k docker --summary
sudo aureport -k docker --failed
```

>  **What to look for:** `uid=` (who called Docker) · `exe=` (what binary ran) · `success=yes/no`

---

## Step 5 — Falco Runtime Detection

### Context and Concept

- **auditd** records what happened — reviewed later
- **Falco** fires the moment it is happening — in real time

Falco uses eBPF to hook into the Linux kernel and watch every system call made by every process — including inside containers. When a system call matches a rule, Falco fires an alert instantly.

**What Falco detects by default:**
- Shell spawned inside a running container
- Container reading `/etc/shadow`
- Unexpected outbound network connections
- Package managers running at runtime
- Writes to filesystem paths that should not change

### Install Falco

```bash
sudo rm -f /etc/apt/sources.list.d/falcosecurity.list
curl -fsSL https://falco.org/repo/falcosecurity-packages.asc | \
  sudo gpg --dearmor -o /usr/share/keyrings/falcosecurity.gpg
echo "deb [signed-by=/usr/share/keyrings/falcosecurity.gpg] https://download.falco.org/packages/deb stable main" | \
  sudo tee /etc/apt/sources.list.d/falcosecurity.list
sudo apt update && sudo apt install -y falco

sudo systemctl start falco-modern-bpf
sudo systemctl enable falco-modern-bpf
sudo systemctl is-active falco-modern-bpf
# Expected: active
```

### Browse Built-in Rules

```bash
sudo cat /etc/falco/falco_rules.yaml | grep "^- rule:" | head -30
sudo grep -A 10 "Terminal shell in container" /etc/falco/falco_rules.yaml | head -15
```

### Create Custom Rules

```bash
sudo tee /etc/falco/falco_rules.local.yaml > /dev/null << 'EOF'
- rule: Suspicious Container Network Tool
  desc: Detects known attack tools running inside containers
  condition: >
    container.id != host and
    (proc.name in (nc, ncat, nmap, telnet, wget, curl) or
     spawned_process and proc.cmdline contains "bash -i")
  output: >
    Suspicious tool in container
    (user=%user.name container=%container.name
     image=%container.image.repository command=%proc.cmdline)
  priority: WARNING
  tags: [network, container, custom]

- rule: Unexpected Write in Container Filesystem
  desc: Write outside /tmp in a container
  condition: >
    container.id != host and
    evt.type in (open, openat) and
    evt.is_open_write=true and
    fd.typechar='f' and
    not fd.name startswith /tmp and
    not fd.name startswith /proc and
    not fd.name startswith /dev
  output: >
    Write to non-temp path (file=%fd.name container=%container.name command=%proc.cmdline)
  priority: WARNING
  tags: [filesystem, container, custom]
EOF

sudo systemctl restart falco-modern-bpf
sleep 3 && sudo systemctl is-active falco-modern-bpf
```

### Trigger Alerts — Two Terminal Exercise

**Terminal 1 — watch Falco live:**
```bash
sudo journalctl -fu falco-modern-bpf
```

**Terminal 2 — trigger alerts:**
```bash
docker run -d --name falco-test myapp:runtime-test && sleep 2

# Trigger 1: Shell in container (built-in rule)
docker exec -it falco-test sh
# Type: exit

# Trigger 2: Suspicious network tool (custom rule)
docker exec falco-test wget http://example.com

# Trigger 3: Write outside /tmp (custom rule)
docker exec falco-test touch /app/suspicious.txt

# Trigger 4: Read sensitive file (built-in rule)
docker exec falco-test cat /etc/shadow

docker rm -f falco-test
```

### Analyse Alerts

```bash
sudo journalctl -u falco-modern-bpf --since "10 minutes ago" \
  | grep -i "warning\|notice\|critical"

sudo journalctl -u falco-modern-bpf --since "10 minutes ago" \
  | grep -i "warning\|notice\|critical" \
  | grep -oP 'rule=\K[^,]+' \
  | sort | uniq -c | sort -rn

sudo systemctl status falco-modern-bpf --no-pager
```

---

# Part 4 — Docker Security Tools Reference

## Trivy — Vulnerability Scanner

| Property | Detail |
|---|---|
| **Type** | Static image scanner |
| **When used** | Before deployment — in CI/CD pipeline |
| **What it scans** | OS packages, Python/npm/go deps, secrets in layers, Dockerfile misconfigs |
| **Output** | CVE ID, severity (CRITICAL/HIGH/MEDIUM/LOW), fixed version |
| **Castle analogy** | Building inspector checking materials before construction |
| **Key command** | `trivy image --severity HIGH,CRITICAL myapp:secure` |

## Docker Bench Security — Configuration Auditor

| Property | Detail |
|---|---|
| **Type** | Host and container configuration auditor |
| **When used** | After host setup, before production deployment |
| **What it checks** | CIS Docker Benchmark — ~100 rules: daemon, TLS, user, capabilities, limits |
| **Output** | PASS / WARN / INFO per check |
| **Castle analogy** | Royal inspector auditing whether the castle follows the kingdom's rulebook |
| **Key command** | `sudo sh docker-bench-security.sh` |

## Falco — Runtime Threat Detection

| Property | Detail |
|---|---|
| **Type** | Real-time runtime security monitor |
| **When used** | Always running in production |
| **How it works** | eBPF hook into Linux kernel — watches every system call |
| **What it detects** | Shell in container, sensitive file reads, unexpected tools, filesystem writes |
| **Output** | Real-time alerts with rule name, container, user, command |
| **Castle analogy** | Guard inside the castle walls shouting "Intruder!" the moment something happens |
| **Key command** | `sudo journalctl -fu falco-modern-bpf` |

## The Key Distinction

| Tool | When | Question it answers |
|---|---|---|
| **Trivy** | Before deployment | What vulnerabilities are in this image? |
| **Docker Bench** | Host setup | Is the Docker host configured correctly? |
| **Falco** | Always, live | Is something suspicious happening right now? |

> Trivy and Docker Bench are **point-in-time checks**. Falco is a **continuous watch** — it never stops looking.

---

# Part 5 — Interview Questions: Direct & Conceptual

---

**Q1. What is the biggest security risk of running a container as root?**

Root inside a container shares the kernel with the host. Combined with capabilities like `SYS_ADMIN` or a writable host path mount, a root container can escape to the host. Even without escape, a compromised root container has full access to everything inside — files, environment variables, network. Always create a dedicated non-root user in the Dockerfile with `adduser -S`.

---

**Q2. What is a distroless image and when would you use one?**

A distroless image contains only the language runtime and the application — no shell, no package manager, no system utilities. Created by Google. You use it for production workloads where you want maximum attack surface reduction. The tradeoff is debuggability: you cannot exec into a distroless container interactively. Teams usually run a debug sidecar image for troubleshooting.

---

**Q3. Explain the difference between Trivy, Docker Bench Security, and Falco.**

Trivy is a pre-deployment static scanner — maps image packages against the CVE database before you ship. Docker Bench Security audits the Docker host configuration against the CIS benchmark — checks daemon settings, TLS, user settings, and container limits. Falco is a runtime monitor — hooks into the Linux kernel via eBPF and fires alerts the moment a container does something suspicious. **Trivy = what you ship, Bench = how the host is configured, Falco = what is happening right now.**

---

**Q4. Why are secrets in Docker ENV instructions dangerous even after rebuilding?**

Docker images are stored as layers. An `ENV` instruction creates a layer with the value in plaintext. Even if a later layer overwrites it, the original layer is still present and extractable with `docker save` and `grep`. Every pull, every copy, every registry mirror carries that secret permanently. Pass secrets at runtime — the image should have zero knowledge of their values.

---

**Q5. What is a Docker log driver? Name three and explain when you would use each.**

A log driver is a host-side component that intercepts container stdout/stderr and routes it somewhere. `json-file` writes to JSON files on the host — good for dev, but logs are lost when the container is removed. `syslog` ships to a syslog daemon — logs survive container removal. `journald` writes to systemd's journal — useful on systemd-based hosts. `awslogs` ships to AWS CloudWatch — used in ECS/EKS. Configured per-container at `docker run` or globally in `daemon.json`.

---

**Q6. What is the CIS Docker Benchmark?**

The CIS (Center for Internet Security) Docker Benchmark is an industry-consensus security configuration guide. It covers host OS configuration, Docker daemon settings, container image practices, container runtime settings, and Swarm configuration. Each check is Level 1 (basic hygiene) or Level 2 (defence-in-depth). Docker Bench Security automates these checks and reports PASS/WARN/INFO.

---

**Q7. What does the HEALTHCHECK instruction do and why does it matter for security?**

HEALTHCHECK tells Docker how to test whether the container is actually serving correctly. Docker probes it on the configured interval and marks the container healthy or unhealthy. Orchestrators use health status to route traffic and restart unhealthy containers. From a security standpoint it prevents zombie containers — running but not serving — from accumulating unobserved.

---

**Q8. What is eBPF and why does Falco use it?**

eBPF (extended Berkeley Packet Filter) is a Linux kernel technology that allows programs to run in a sandboxed environment inside the kernel without modifying kernel source code. Falco uses eBPF to attach probes to kernel system calls — every `open()`, `exec()`, `connect()` made by any process is visible in real time. More stable than a kernel module and harder to bypass than userspace monitoring.

---

**Q9. What is the difference between image scanning and runtime security?**

Image scanning (Trivy) is static — analyses the image before it runs, reports known vulnerabilities. It cannot detect behaviour. Runtime security (Falco) is dynamic — observes what the running container actually does. A container can pass all Trivy scans and still be compromised at runtime — for example, an attacker using a legitimate binary in an unexpected way. **Both layers are necessary.**

---

**Q10. What Linux capabilities should you drop for a typical web application container?**

Drop ALL with `--cap-drop ALL`, then add back only what is needed. For a web server on port 8080+, you need nothing. For port 80, add `NET_BIND_SERVICE`. Never grant: `SYS_ADMIN`, `NET_ADMIN`, `SYS_PTRACE`, `SETUID`, `SETGID`.

---

# Part 6 — Troubleshooting Questions

---

**Q1. Trivy shows 0 vulnerabilities but the security team says the image is not safe. What could they mean?**

Zero CVEs does not mean zero risk. (1) The image runs as root — Trivy does not flag this. (2) Secrets are hardcoded in ENV — secret scanning may not be enabled. (3) Logic vulnerabilities unrelated to packages. (4) Trivy database not updated — run `trivy image --download-db-only` first. (5) Application dependencies not scanned — use `trivy fs .` in addition.

---

**Q2. Your container log file has grown to 40 GB and filled the host disk. How do you prevent this?**

Immediate fix: `docker rm -f` the container (logs deleted), or truncate: `sudo truncate -s 0 /var/lib/docker/containers/<id>/<id>-json.log`. Prevention: set `max-size` and `max-file` in `daemon.json` and restart Docker. For production, move to a centralised log driver so logs leave the host entirely.

---

**Q3. Falco is installed but generating no alerts even when you exec into a container. What do you check?**

(1) Right service? `sudo systemctl is-active falco-modern-bpf` — name matters. (2) eBPF probe loaded? `sudo journalctl -u falco-modern-bpf | head -50`. (3) Custom rules YAML error? `sudo falco -L`. (4) Wrong unit — some installs use `falco` not `falco-modern-bpf`. (5) Kernel supports eBPF? `uname -r` — need 4.14+.

---

**Q4. `docker exec -it mycontainer sh` fails with "exec: sh: not found". Why?**

The container is distroless or minimal — no shell is a security feature. For debugging: (1) Use the debug image variant: `gcr.io/distroless/python3-debian11:debug` which includes busybox. (2) Use `kubectl debug` in Kubernetes to attach an ephemeral debug container. (3) Use `docker logs` — most issues are visible without a shell.

---

**Q5. auditd is installed but `ausearch -k docker` returns no results. What is wrong?**

(1) Rules not active — `sudo auditctl -l | grep docker`. If empty: `sudo augenrules --load`. (2) Restart auditd: `sudo systemctl restart auditd`. (3) `ausearch` only shows events that occurred **after** rules were loaded — generate a new Docker event and check again.

---

**Q6. Your CI/CD pipeline fails at Trivy scan with "CRITICAL: 3". How do you decide whether to block?**

Evaluate: (1) Is a fix available? `trivy image --severity CRITICAL` shows the fixed-in field — if fix exists, upgrade. (2) Is the package actually used? (3) Attack vector — network-accessible is higher priority than local. (4) Add `.trivyignore` for accepted CVEs with a review date. (5) Policy: block on CRITICAL with fix available, warn on CRITICAL without fix.

---

**Q7. A container was running as root in production for 6 months. You have now patched it. What else do you check?**

(1) Volume mounts — any host paths mounted that should not be? (2) Capabilities — `docker inspect` and check `CapAdd`. (3) Rescan with Trivy — 6 months of accumulated CVEs. (4) auditd — check Docker socket access during that period. (5) Review `daemon.json` — userns-remap, TLS, live-restore. (6) Check all other containers on the same host.

---

# Part 7 — Scenario-Based Questions

---

**Q1. You are joining a startup as their first DevOps engineer. Images run from `ubuntu:latest` as root with no scanning. Where do you start?**

Prioritise by impact and effort. First: enforce non-root — a Dockerfile change deployable this week. Second: replace `ubuntu:latest` with `python:3.x-alpine`. Third: add Trivy to CI/CD as non-blocking warnings, then tighten to blocking after a two-week baseline. Fourth: add `max-size` log limits to `daemon.json`. Fifth: install Falco — immediate visibility without changing any deployment process. Do not try to fix everything at once — each is a separate PR.

---

**Q2. Your app uses `curl` at runtime to call a payment API. Your Falco rule flags curl as suspicious. How do you resolve this without disabling the rule?**

Narrow the rule scope. Options: (1) Use `container.image.repository` to whitelist only the payment service: add `and not container.image.repository = "mycompany/payment-service"`. (2) Use `container.name` if predictable. (3) Allow the specific domain: `and not proc.cmdline contains "api.payment.com"`. Never disable a rule — narrow its scope.

---

**Q3. A security audit finds `/var/run/docker.sock` mounted into a container. Why is this critical?**

Mounting the Docker socket gives that container full control of the Docker daemon. From inside you can run `docker run --privileged -v /:/host ubuntu chroot /host` — full root access to the host filesystem. Complete container escape. Fix: (1) Remove the socket mount immediately. (2) If the container needs Docker access, use `Tecnativa/docker-socket-proxy` allowing only specific read-only API calls. (3) Add a Falco rule to alert if socket is ever mounted again.

---

**Q4. You need to store a database password that 10 microservices need at runtime. How do you handle this?**

Never put it in the image or `docker-compose.yml` in plaintext. Options in order of preference: (1) **Docker Secrets** (Swarm) — encrypted, injected at `/run/secrets/<name>`, not visible in `docker inspect`. (2) **AWS Secrets Manager / Azure Key Vault** — fetched at startup using an IAM role. (3) **HashiCorp Vault** with a sidecar agent. (4) Environment variables at `docker run` — better than baking in the image, but visible in `docker inspect`. Prefer options 1–3 for production.

---

**Q5. Your team wants distroless for all Python services. A junior developer objects: "we can't debug anything." How do you respond?**

Acknowledge the concern — it is legitimate. Propose a structured solution: (1) Build two targets — a `debug` target using `python:3.11-alpine` for CI/development, and a `production` target using distroless for deployment. (2) Use `docker logs` first — most issues are visible there. (3) In Kubernetes, use `kubectl debug` to attach an ephemeral debug container. (4) Implement structured JSON logging — debugging done by reading logs is operationally superior to exec-ing into containers anyway.

---

# Appendix — Quick Reference Command Sheet

## Image Building & Scanning

```bash
docker build -f Dockerfile.secure -t myapp:secure .
docker images | grep myapp
trivy image myapp:secure
trivy image --severity HIGH,CRITICAL myapp:secure
docker history myapp:secure --no-trunc
docker exec <container> id
docker inspect <container> --format='{{.Config.User}}'

# Search layers for secrets
docker save myapp:secure -o img.tar
tar -xf img.tar -C extract/ && grep -r "SECRET" extract/
```

## Logging

```bash
docker logs <container>
docker logs -f <container>
docker logs --tail 100 <container>

CONTAINER_ID=$(docker inspect <name> -f '{{.Id}}')
sudo ls -lh /var/lib/docker/containers/${CONTAINER_ID}/

sudo nano /etc/docker/daemon.json
sudo systemctl restart docker
docker info | grep -A3 "Logging Driver"
```

## auditd

```bash
sudo auditctl -l | grep docker
sudo augenrules --load
sudo ausearch -k docker -ts today
sudo aureport -k docker --summary
sudo aureport -k docker --failed
```

## Falco

```bash
sudo systemctl status falco-modern-bpf --no-pager
sudo systemctl is-active falco-modern-bpf
sudo journalctl -fu falco-modern-bpf
sudo journalctl -u falco-modern-bpf --since "10 minutes ago" \
  | grep -i "warning\|notice\|critical"
sudo falco -L
sudo cat /etc/falco/falco_rules.local.yaml
sudo systemctl restart falco-modern-bpf
```

## Docker Bench Security

```bash
cd ~/docker-bench-security
sudo sh docker-bench-security.sh
sudo sh docker-bench-security.sh 2>/dev/null | tee bench-results.txt
grep -E "WARN|PASS" bench-results.txt | head -30
```

## Security Hardening Checklist

| Control | Priority |
|---|---|
| Minimal base image (Alpine/distroless) | Required |
| Multi-stage build — no build tools in runtime | Required |
| Run as non-root user (`adduser -S`) | Required |
| No secrets in ENV or COPY | Required |
| Add HEALTHCHECK | Required |
| Set log `max-size` and `max-file` | Required |
| Scan with Trivy in CI/CD | Required |
| Run Docker Bench on every host | Required |
| Install and configure Falco | Required |
| Configure auditd Docker rules | Required |
| Drop unnecessary Linux capabilities | Recommended |
| Use read-only filesystem (`--read-only`) | Recommended |
| Apply seccomp profile | Recommended |
| Use Docker Secrets for credentials | Recommended |

---

## Lab Journey Summary

| Stage | What You Did |
|---|---|
| Lab 1 Steps 1–2 | Built and scanned vulnerable image — made risk visible |
| Lab 1 Steps 3–5 | Multi-stage → Alpine → Distroless — shrinking attack surface |
| Lab 1 Steps 6–7 | Removed secrets, added non-root user and health check |
| Lab 1 Steps 8–9 | Measured improvement, ran CIS benchmark |
| Lab 2 Steps 1–3 | Structured logging with rotation and centralisation |
| Lab 2 Steps 4–5 | auditd + Falco — full observability and real-time detection |

> **The core principle:** Every package you remove is a vulnerability that cannot be exploited. Every tool you exclude is a weapon an attacker cannot use. Every secret you keep out of the image is a credential that cannot be stolen from it.

---

*— End of Document —*

**Rahul Chaubey**  
Ex-AWS | Ex-Microsoft | Ex-Oracle | 2 Decades of Industry Experience  
Cloud, DevOps & AI Architecture  
YouTube: [https://www.youtube.com/@BuildAutomateArchitect](https://www.youtube.com/@BuildAutomateArchitect)  
Build Automate Architect

*© 2025 Build Automate Architect. All rights reserved.*
