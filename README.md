# Hi, I'm Iheb 👋

**Linux & PostgreSQL System Administrator** — I keep production servers and databases healthy, automate the boring parts, and like bringing AI into ops work.

- 🐧 Day to day: RHEL servers, PostgreSQL (streaming replication, backup/restore), monitoring, patching, certificates, DNS
- ⚙️ Automating with Bash, Puppet, Git and Terraform
- 🤖 Background in web/mobile development and AI integration — now applying it to infrastructure
- 📚 Currently learning: **RHCSA (Red Hat System Administration)**, PostgreSQL DBA, Ansible

---

## 🛠️ Tech stack

**Systems:** ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black) ![Red Hat](https://img.shields.io/badge/Red%20Hat-EE0000?style=flat&logo=redhat&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white) ![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat&logo=proxmox&logoColor=white) ![VMware](https://img.shields.io/badge/VMware-607078?style=flat&logo=vmware&logoColor=white)

**Databases:** ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white) ![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat&logo=oracle&logoColor=white)

**Automation & monitoring:** ![Puppet](https://img.shields.io/badge/Puppet-FFAE1A?style=flat&logo=puppet&logoColor=black) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) ![Zabbix](https://img.shields.io/badge/Zabbix-D40000?style=flat&logo=zabbix&logoColor=white)

**Development:** ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat&logo=flutter&logoColor=white)

---

## 🚧 What I'm building

| Project | What it is | Status |
|---|---|---|
| **[linux-ops-runbooks](https://github.com/ihebooo/linux-ops-runbooks)** | 13 runbooks from real operations, Bash health checks with ShellCheck CI, and a PostgreSQL primary/standby lab (failover tested in CI) | ✅ live |
| **[pg-health-report](https://github.com/ihebooo/pg-health-report)** | One read-only Bash script that reports PostgreSQL health (cache, connections, bloat, vacuum, indexes, replication) — CI against PostgreSQL 16 | ✅ v0.1.0 |
| **[linux-db-tuning-check](https://github.com/ihebooo/linux-db-tuning-check)** | Read-only Bash check of a Linux host's kernel/OS settings for a database server (swappiness, THP, I/O scheduler, ulimits) with OK / WARN / CRIT hints | ✅ v0.1.0 |
| **[monitoring-in-a-box](https://github.com/ihebooo/monitoring-in-a-box)** | Prometheus + node_exporter + Alertmanager + PostgreSQL and HTTPS exporters + Grafana in one Docker Compose file; alerts and dashboards tested in CI | ✅ v0.1.0 |
| **[zabbix-templates](https://github.com/ihebooo/zabbix-templates)** | Zabbix 7.0 templates for TLS certificate expiry and PostgreSQL replication; CI imports them into a real Zabbix server and checks the alerts fire | ✅ live |
| **ansible-rhel-baseline** | Harden and provision a RHEL-compatible server with Ansible | 📝 planned |
| **dns-cache-lab** | Local Unbound DNS cache — measuring how much query load it removes | 📝 planned |
| **rhcsa-notes** | My notes and exercises while preparing for the RHCSA | 📝 planned |

---

## 📫 Reach me

Open an issue on any repo, or connect with me on LinkedIn.

![GitHub stats](https://github-readme-stats.vercel.app/api?username=ihebooo&show_icons=true&hide_border=true)
