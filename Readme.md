# Odoo 17 ERP with Docker (Learning Project)

This repository documents my learning process setting up **Odoo 17** with **Docker Compose** and **PostgreSQL**, focusing on persistence, permissions, and production-ready concepts.

---

## Objectives

* Understand Odoo architecture (Odoo + PostgreSQL)
* Learn Docker Compose using a real ERP scenario
* Persist data using Docker volumes
* Apply good practices for configuration, permissions, and security

---

##  Architecture (Conceptual)

User → Browser → **Odoo (port 8069)** → Docker network → **PostgreSQL** → Persistent volumes

* **Odoo**: Web server + business logic
* **PostgreSQL**: Database engine
* **Docker Compose**: Orchestrates services
* **Volumes**: Persist data across restarts

---

##  Project Structure

```text
odooDocker/
├── docker-compose.yml      # Service orchestration
├── .gitignore              # Git exclusions
├── README.md               # Project documentation
├── config/
│   └── odoo.conf.example   # Example Odoo configuration
├── addons/
│   └── .gitkeep            # Placeholder for custom modules
├── data/                   # Persistent volumes (ignored by git)
│   ├── postgres/
│   └── odoo/
```

---

##  Prerequisites

* Ubuntu (tested on Ubuntu Noble)
* Docker
* Docker Compose (plugin)

Verify installation:

```bash
docker --version
docker compose version
```

---

##  Quick Start (Local Development)

1. Clone the repository

```bash
git clone https://github.com/MariusDscientist/odoo-docker-dev-SetUp
cd odoo-docker-dev-SetUp
```

2. Create local configuration from example

```bash
cp config/odoo.conf.example config/odoo.conf
```

3. Start services

```bash
docker compose up
```

4. Open Odoo in your browser

```
http://localhost:8069
```

5. Create your first database from the UI (use demo data for learning)

---

##  Data Persistence

* PostgreSQL data is stored in `data/postgres/`
* Odoo filestore, sessions, and attachments are stored in `data/odoo/`

These folders are **ignored by git** and persist across container restarts.

---

##  Common Issue: Permission denied on /var/lib/odoo

### Problem

Odoo fails with:

```text
PermissionError: [Errno 13] Permission denied: '/var/lib/odoo/.local'
```

### Cause

The mounted volume is owned by the host user, not by the `odoo` user inside the container.

### Solution

```bash
sudo chown -R 101:101 data/odoo
```

### Explanation

The official Odoo image runs as user **UID 101**. Volumes must be writable by this user.

---

##  Security Notes

* Do **not** commit real passwords or databases
* Keep `config/odoo.conf` out of git; use `.example` files
* The Odoo **Master Password** controls database operations

---

##  Next Steps

* Explore Odoo apps using demo data
* Add custom modules under `addons/`
* Document learnings and issues
* Prepare a production-ready setup (Nginx + HTTPS)

---

##  Learning Mindset

This project prioritizes understanding **why things work**, not just making them run.
