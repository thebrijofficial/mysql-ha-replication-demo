# 🗄️ MySQL High Availability (HA) Replication Demo

A hands-on project demonstrating **MySQL Master–Slave replication** for high availability, data redundancy, and minimal downtime during maintenance or failure scenarios.

This project showcases **real-world database reliability engineering**, built and automated using **Linux, Bash, and MySQL**.

---

## 🧠 Objective
To simulate a **production-like MySQL environment** with:
- A Master node (write)
- A Slave node (read replica)
- Automated backups and failover scripts
- Replication monitoring and verification

---

## ⚙️ Architecture
Client
│
▼
[ Master DB ] ← Replication → [ Slave DB ]
│
└──> Automated Backup & Monitoring
*(see `architecture-diagram.png` for visual representation)*

---

## 🧰 Tech Stack
- **OS:** RHEL / CentOS / Ubuntu  
- **Database:** MySQL 8.x  
- **Scripting:** Bash  
- **Tools:** Rsync, Cron, MySQL CLI, Docker (optional)

---

## 📂 Repository Structure
| Folder | Description |
|--------|-------------|
| `master/` | Configurations and setup scripts for Master DB |
| `slave/` | Configurations and setup scripts for Slave DB |
| `scripts/` | Backup, verification, and failover scripts |
| `docker/` | Dockerized setup for quick local testing |
| `docs/` | Documentation, troubleshooting, and references |

---

## 🚀 Setup Instructions

### 1️⃣ Configure Master
```bash
cd master
sudo bash setup_master.sh
mysql -u root -p < create_repl_user.sql
