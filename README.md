# 🗄️ Databases Repository (Docker Compose & Swarm)

This repository contains **independent Docker Compose / Docker Swarm stack files**
for running popular databases in a clean, modular, and production‑ready way.

Each database is isolated and can be deployed **individually** without
any dependency on other services.

---

## 📦 Supported Databases
- PostgreSQL
- MySQL
- MariaDB
- MongoDB
- Redis
- etcd

Each database has its **own configuration file** and can be started or removed
independently.

---

## 📁 Repository Structure
```text

docker-databases/
├── postgres/
│   ├── Dockerfile
│   └── docker-compose.yml
├── mysql/
│   ├── Dockerfile
│   └── docker-compose.yml
├── mariadb/
│   ├── Dockerfile
│   └── docker-compose.yml
├── mongodb/
│   ├── Dockerfile
│   └── docker-compose.yml
├── redis/
│   ├── Dockerfile
│   └── docker-compose.yml
├── etcd/
│   ├── Dockerfile
│   └── docker-compose.yml
└── README.md
