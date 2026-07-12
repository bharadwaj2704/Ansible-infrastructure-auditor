# 🔐 Ansible Security Audit Project

This project automates essential Linux security hardening tasks using **Ansible**. It runs across **multiple OS types (Ubuntu & RedHat)** and demonstrates real-world DevOps practices including **Vault**, **firewall setup**, **SSH hardening**, and **audit scans**.

---

## 📁 Project Structure
├── inventory # Ansible inventory file
├── security_audit.yml # Main playbook
├── secrets.yml # Encrypted with Ansible Vault
├── README.md # This file


---

## 🚀 Features Implemented

| Task | Description |
|------|-------------|
| ✅ Firewall Setup | Enables `ufw` on Ubuntu and `firewalld` on RedHat |
| ✅ SSH Hardening  | Disables password login, enforces key-based access |
| ✅ Package Upgrade | Updates and upgrades all packages securely |
| ✅ Vault Usage | Stores secret values securely using Ansible Vault |
| ✅ Permission Audit | Finds files with `777` permissions (security risk) |

---

## 🔧 Technologies Used

- Ansible
- AWS EC2 (Ubuntu & RedHat)
- Ansible Vault
- YAML, SSH, Bash

---

## ⚙️ How to Run

```bash
ansible-playbook -i inventory security_audit.yml --ask-vault-pass

