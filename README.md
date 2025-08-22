# Ansible LEMP Stack Deployment
This project automates the deployment of a **LEMP stack** (Linux, Nginx, MariaDB, PHP) on a target server using **Ansible**.  
It is designed to simplify server provisioning and configuration, making it reproducible and efficient.

---

## 🚀 Features
- Installs and configures **Nginx** as the web server
- Sets up **MySQL** for database management
- Installs and configures **PHP**
- Uses **Ansible playbooks** for automation
- Tested on **Ubuntu 22.04 LTS**

---

## 📂 Project Structure
ansible-lemp-portfolio/
│── playbooks/
│ └── site.yml # Main playbook
│── inventories/
│ └── prod/
│ └── hosts.ini # Inventory file
│── group_vars/
│ └── all.yml # Playbook variables

---

## 🛠️ Requirements
- Ansible `>= 2.12`
- Python installed on the target server
- SSH access to the target server
- Linux target machine (Ubuntu tested)

---

## ▶️ How to Use
1. Clone this repository:
   ```bash
   git clone git@github.com:DilumJay/Ansible-LEMP-deployment.git
   cd ansible-lemp-portfolio
2. Update inventories/prod/hosts.ini with your server details:
   [web_server]
   your_server_ip ansible_user=your_user
3. Run the main playbook
   ansible-playbook -i inventories/prod/hosts.ini playbooks/site.yml

---

📌 Notes

Customize variables in vars/variables.yml (e.g., MySQL root password, PHP version).
This project is for learning and demonstrating Ansible automation skills.

---

👤 Author
Dilum Jayaweera
https://www.linkedin.com/in/dilumjayaweera/

---
