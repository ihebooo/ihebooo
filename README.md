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

## 🧰 Tools I built

Small tools for Linux and PostgreSQL servers, plus my RHCSA study notes, all checked in CI on every push. The check scripts never change anything on your servers.

| Tool | What it does | Release |
|---|---|---|
| **[pg-health-report](https://github.com/ihebooo/pg-health-report)** | One read-only script: PostgreSQL health report (cache, connections, bloat, vacuum, indexes, slow queries, replication) with OK / WARN / CRIT, Markdown, HTML or JSON | [v0.2.0](https://github.com/ihebooo/pg-health-report/releases/tag/v0.2.0) |
| **[linux-db-tuning-check](https://github.com/ihebooo/linux-db-tuning-check)** | Is this Linux host tuned for a database? Kernel/OS checks with the fix for each, plus suggested `postgresql.conf` values | [v0.2.0](https://github.com/ihebooo/linux-db-tuning-check/releases/tag/v0.2.0) |
| **[monitoring-in-a-box](https://github.com/ihebooo/monitoring-in-a-box)** | Prometheus, Alertmanager, exporters and Grafana in one Docker Compose file, with PostgreSQL and certificate alerts and a 10-minute guide | [v0.1.0](https://github.com/ihebooo/monitoring-in-a-box/releases/tag/v0.1.0) |
| **[zabbix-templates](https://github.com/ihebooo/zabbix-templates)** | Zabbix 7.0 templates for TLS certificate expiry and PostgreSQL replication, tested on a real Zabbix server in CI | [v0.1.0](https://github.com/ihebooo/zabbix-templates/releases/tag/v0.1.0) |
| **[ansible-role-unbound-cache](https://github.com/ihebooo/ansible-role-unbound-cache)** | Ansible role: a local DNS cache so busy servers stop flooding the central DNS, Molecule-tested on 3 distributions | [v0.1.0](https://github.com/ihebooo/ansible-role-unbound-cache/releases/tag/v0.1.0) |
| **[ansible-rhel-baseline](https://github.com/ihebooo/ansible-rhel-baseline)** | Ansible role: a hardened baseline for a new RHEL-compatible server (SSH keys only, admin users, sudo, firewalld, chrony, auditd), Molecule-tested on Rocky Linux 9 and AlmaLinux 9 | [v0.1.0](https://github.com/ihebooo/ansible-rhel-baseline/releases/tag/v0.1.0) |
| **[linux-ops-runbooks](https://github.com/ihebooo/linux-ops-runbooks)** | 13 runbooks from real operations, Bash checks, and a PostgreSQL primary/standby lab with failover tested in CI | [v0.1.0](https://github.com/ihebooo/linux-ops-runbooks/releases/tag/v0.1.0) |
| **[rhcsa-notes](https://github.com/ihebooo/rhcsa-notes)** | My RHCSA (EX200, RHEL 9) preparation: commands and exercises with solutions per exam objective, and a 15-task practice exam with a script that checks the answers | notes |

**Next:** the last two objectives in `rhcsa-notes`: essential tools and simple shell scripts

---

## 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Iheb%20Mahmoudi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ihab-mahmoudi/)

Questions or ideas about a tool? Open an issue on its repo.
