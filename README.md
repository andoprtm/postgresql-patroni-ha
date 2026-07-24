# postgresql-patroni-ha
# PostgreSQL High Availability Lab with Patroni

> A production-inspired PostgreSQL High Availability (HA) laboratory built using Patroni, etcd, HAProxy, PgBouncer, and pgBackRest.

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-blue)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420)
![Patroni](https://img.shields.io/badge/Patroni-4.x-success)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Overview

This project documents the design, implementation, and testing of a PostgreSQL High Availability cluster intended to simulate a production environment.

The primary objective is to demonstrate practical PostgreSQL administration skills including:

- High Availability
- Streaming Replication
- Automatic Failover
- Cluster Management
- Backup & Recovery
- Performance Monitoring
- Disaster Recovery
- Linux System Administration

This repository focuses not only on installation but also on operational procedures, troubleshooting, and best practices.

---

# Project Objectives

This lab was created to simulate an enterprise PostgreSQL deployment while remaining reproducible on a personal virtualization environment.

Main goals:

- Build a three-node PostgreSQL cluster
- Configure Patroni automatic failover
- Deploy an etcd Distributed Configuration Store
- Configure HAProxy
- Configure PgBouncer
- Implement pgBackRest
- Perform failover testing
- Document disaster recovery procedures
- Document operational runbooks

---

# Architecture

```
                    Client
                       │
                 HAProxy (VIP)
                       │
          ┌────────────┴────────────┐
          │                         │
     PostgreSQL Node1          PostgreSQL Node2
      Patroni (Leader)         Patroni (Replica)
          │                         │
          └────────────┬────────────┘
                       │
                PostgreSQL Node3
                Patroni (Replica)

               etcd Cluster
        Node1    Node2    Node3
```

---

# Technology Stack

| Component | Version |
|------------|---------|
| Ubuntu Server | 24.04 LTS |
| PostgreSQL | 17 |
| Patroni | Latest Stable |
| etcd | Latest Stable |
| HAProxy | Latest Stable |
| PgBouncer | Latest Stable |
| pgBackRest | Latest Stable |

---

# Lab Environment

| Host | Role |
|------|------|
| pg01 | PostgreSQL + Patroni + etcd |
| pg02 | PostgreSQL + Patroni + etcd |
| pg03 | PostgreSQL + Patroni + etcd |
| haproxy01 | HAProxy |

---

# Features

✔ PostgreSQL Streaming Replication

✔ Automatic Leader Election

✔ Automatic Failover

✔ HAProxy Load Balancing

✔ PgBouncer Connection Pooling

✔ Backup using pgBackRest

✔ WAL Archiving

✔ Point-in-Time Recovery

✔ Monitoring Ready

---

# Repository Structure

```
docs/
configs/
scripts/
sql/
examples/
diagrams/
troubleshooting/
```

---

# Project Roadmap

- [x] Repository Structure
- [x] PostgreSQL Installation
- [x] etcd Cluster
- [x] Patroni Configuration
- [x] Streaming Replication
- [x] HAProxy
- [x] PgBouncer
- [x] Monitoring
- [x] Backup
- [x] Restore
- [x] Disaster Recovery
- [x] Performance Tuning

---

# Skills Demonstrated

- PostgreSQL Administration
- Linux Administration
- Bash Scripting
- High Availability
- Disaster Recovery
- Backup Strategy
- Cluster Management
- Performance Analysis
- Incident Troubleshooting

---

# Future Improvements

- Prometheus
- Grafana
- Keepalived
- SSL Encryption
- Ansible Automation
- Kubernetes Deployment
- Multi-Datacenter Replication

---

# License
