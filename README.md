# Automated EC2 Provisioning and Apache Web Server Deployment on AWS Using Ansible

**Author:** Shobhit Yadav | [LinkedIn](https://www.linkedin.com/in/raoshobhityadav40)  
**Project Type:** AWS Cloud Automation (Infrastructure Provisioning & Configuration Management)  
**Tech Stack:** Ansible • AWS EC2 • RHEL 9 • Amazon Linux 2023 • AWS CLI • Python / Boto3 / Botocore • SSH • Apache (`httpd`)  
**Region:** `ap-south-1` (Mumbai) | **Playbook:** [`create-ec2.yml`](./create-ec2.yml) | **Full Report:** [`DOCUMENTATION.md`](./DOCUMENTATION.md)

> **Quick Note:** This `README.md` gives a clean, easy-to-scan overview for reviewers and interviewers. For step-by-step setup, module details, and line-by-line playbook explanations, read **[`DOCUMENTATION.md`](./DOCUMENTATION.md)**.

---

## Overview

- **Ansible** automates infrastructure and server setup using simple YAML playbooks without installing agents on target servers.
- **AWS EC2** provides virtual servers in the AWS cloud.

**Goal of this project:** Use one Ansible playbook ([`create-ec2.yml`](./create-ec2.yml)) to automatically:
1. Create an AWS Security Group (`ansible-apache-sg`).
2. Launch an Amazon Linux 2023 EC2 instance (`ansible-apache-server`).
3. Wait for SSH to become ready and connect automatically.
4. Install Apache (`httpd`), start the service, and publish a custom webpage.

---

## How It Works

```mermaid
flowchart LR
    A["RHEL 9 Ansible Controller<br/>(ansible-server)"] -- "1. Play 1 (AWS API)<br/>Create SG & Launch EC2" --> B["AWS EC2 (ap-south-1)<br/>ansible-apache-server<br/>IP: 13.233.31.170"]
    A -- "2. Play 2 (SSH as ec2-user)<br/>Install httpd & Deploy HTML" --> B
    C["Browser"] -- "3. HTTP (Port 80)" --> B
```

1. **Play 1 (`localhost`):** Uses AWS APIs to create the security group, launch the EC2 instance, grab its new public IP (`13.233.31.170`), add it to a temporary inventory, and wait for SSH (port `22`).
2. **Play 2 (`apache_servers`):** Connects via SSH as `ec2-user`, installs `httpd`, starts and enables the Apache service, and writes `/var/www/html/index.html`.

---

## Tech Stack at a Glance

| Tool | What It Does Here |
| :--- | :--- |
| **Ansible** | Runs the automation playbook from the controller (`ansible-core 2.14` observed in output). |
| **AWS EC2** | Runs the `t3.micro` web server (`ansible-apache-server`) in `ap-south-1`. |
| **RHEL 9** | OS of the Ansible controller server (`ansible-server`). |
| **Amazon Linux 2023** | OS on the provisioned EC2 instance (`ami-0fc046003f946a104`, Python 3.9). |
| **AWS CLI** | Used for AWS credential setup and environment checks. |
| **Python, Boto3 & Botocore** | Lets Ansible's `amazon.aws` modules talk to AWS APIs. |
| **SSH** | Connects Ansible to the new EC2 instance using key pair `ansible-apache-key`. |
| **Apache (`httpd`)** | Web server serving the custom webpage on port `80`. |

---

## Setup, AWS Auth & Key Pair (Summary)

- **Controller Setup:** RHEL 9 server with Ansible, `amazon.aws` collection, AWS CLI, Python, `boto3`, and `botocore`.
- **AWS Auth:** Configured on the controller with EC2 permissions for `ap-south-1` *(exact pre-run credential commands were not captured in screenshots)*.
- **SSH Key Pair:** Uses EC2 key pair `ansible-apache-key`, with the private key saved at `/root/.ssh/ansible-apache-key.pem` on the controller for `ec2-user` login.

> See **[`DOCUMENTATION.md`](./DOCUMENTATION.md#5-initial-environment-setup-and-prerequisites)** for full setup and authentication details.

---

## Playbook Tasks & Modules Used

| Step | Module | What It Does |
| :--- | :--- | :--- |
| 1 | `amazon.aws.ec2_security_group` | Creates `ansible-apache-sg` (SSH `22` from `3.110.177.94/32`, HTTP `80` from `0.0.0.0/0`). |
| 2 | `amazon.aws.ec2_instance` | Launches `t3.micro` instance `ansible-apache-server` with a public IP. |
| 3 | `ansible.builtin.debug` | Prints the assigned public IP (`13.233.31.170`). |
| 4 | `ansible.builtin.add_host` | Adds the new EC2 IP to Ansible's in-memory `apache_servers` group. |
| 5 | `ansible.builtin.wait_for` | Waits until SSH port `22` is open (`delay: 10`, `timeout: 300`). |
| 6 | `ansible.builtin.dnf` | Installs Apache (`httpd`) on the EC2 instance. |
| 7 | `ansible.builtin.service` | Starts `httpd` and enables it on boot. |
| 8 | `ansible.builtin.copy` | Writes the custom HTML page to `/var/www/html/index.html`. |

> See **[`DOCUMENTATION.md`](./DOCUMENTATION.md#9-task-by-task-playbook-explanation)** for the line-by-line playbook walkthrough.

---

## Proof of Work (Screenshots)

### 1. Ansible Playbook Output
![Figure 1: Ansible Playbook Execution Output](image/Ansible%20Playbook%20Execution%20Output.png)

- **Figure 1 — Playbook Execution (`ansible-playbook create-ec2.yml`):**
  - Proves both plays ran end-to-end with **0 failures** (`localhost: ok=5 changed=3`, `apache_server: ok=3 changed=3`).
  - Shows the new public IP (`13.233.31.170`) and the first-time SSH host fingerprint confirmation (`yes`).

### 2. AWS Security Group
![Figure 2: AWS Security Group Configuration](image/AWS%20Security%20Group%20Configuration.png)

- **Figure 2 — Security Group (`sg-098de637340b0095b` / `ansible-apache-sg`):**
  - Proves the security group was created in `vpc-095a85785428acba9` (`ap-south-1`) with **2 inbound rules** (SSH port `22` and HTTP port `80`) and **1 outbound rule**.
  - *Note:* The Source CIDR column is scrolled off-screen in this capture; [`create-ec2.yml`](./create-ec2.yml#L22-L31) sets `3.110.177.94/32` for SSH and `0.0.0.0/0` for HTTP.

### 3. Provisioned EC2 Instance
![Figure 3: AWS EC2 Instance Detail](image/AWS%20EC2%20Instance%20detail.png)

- **Figure 3 — EC2 Instance Summary (`i-09485b56f8a192d72` / `ansible-apache-server`):**
  - Proves the `t3.micro` instance is **Running** in `ap-south-1` with Public IP **`13.233.31.170`**, Private IP `172.31.38.25`, and `IMDSv2: Required`.

### 4. Deployed Apache Website
![Figure 4: Apache Web Server Website](image/Apache%20Web%20Server%20Website.png)

- **Figure 4 — Live Webpage in Browser:**
  - Proves Apache (`httpd`) is running and serving `/var/www/html/index.html` with **"Welcome to Apache Web Server"** and **"Deployed using Ansible on AWS EC2"**.
  - *Note:* The browser URL bar is cropped out of this screenshot; the instance IP `13.233.31.170` is verified in Figures 1 and 3.

---

## Key Takeaways & Next Steps

### Skills Gained
- Provisioning AWS EC2 instances and Security Groups using Ansible (`amazon.aws`).
- Passing dynamic cloud outputs (`register`, `add_host`, `wait_for`) directly into remote SSH configuration tasks.
- Automating Apache setup on Amazon Linux 2023 from a RHEL 9 controller.

### Future Enhancements
- **Multiple EC2 Instance Provisioning:** Extend the Ansible playbook to launch multiple EC2 instances in a single execution using a configurable instance count, with automated Apache installation and deployment across all instances.
- **Ansible Roles:** Split provisioning and Apache setup into reusable roles.
- **Dynamic Inventory:** Use `amazon.aws.aws_ec2` instead of temporary `add_host` for ongoing server management.
- **Variables & Vault:** Move VPC, subnet, AMI, and IP values into separate variable files (with Ansible Vault for secrets).
- **Zero-Touch SSH & HTTPS:** Automate `known_hosts` handling (`ssh-keyscan`) and add HTTPS/TLS + systemd handlers.

---

📖 **Want the deep dive?** Read the full technical report in **[`DOCUMENTATION.md`](./DOCUMENTATION.md)**.
