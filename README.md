# Automated EC2 Provisioning and Apache Web Server Deployment on AWS Using Ansible

<div align="center">

| Project Attribute | Details |
| :--- | :--- |
| **Project Title** | Automated EC2 Provisioning and Apache Web Server Deployment on AWS Using Ansible |
| **Author** | Shobhit Yadav |
| **Project Type** | Infrastructure as Code (IaC) & Configuration Management — AWS Cloud Automation |
| **Primary Stack** | Ansible, AWS EC2, RHEL 9 (Controller), Amazon Linux 2023 (Target), Apache (`httpd`), Python / Boto3 / Botocore, AWS CLI, SSH |
| **AWS Region** | `ap-south-1` (Asia Pacific — Mumbai) |
| **Playbook** | [`create-ec2.yml`](./create-ec2.yml) |
| **Detailed Technical Report** | [`DOCUMENTATION.md`](./DOCUMENTATION.md) |

</div>

> **For Reviewers & Interviewers:** This `README.md` provides a concise, architecture-first overview and verification summary with proof-of-work screenshots. For the complete, in-depth technical report—including environment setup, authentication mechanics, module specifications, and a line-by-line playbook breakdown—see **[`DOCUMENTATION.md`](./DOCUMENTATION.md)**.

---

## 1. Introduction

**Ansible** is an open-source, agentless IT automation engine that uses declarative YAML playbooks over SSH (or local API modules) to provision infrastructure and configure systems consistently. **Amazon EC2 (Elastic Compute Cloud)** provides scalable, on-demand virtual compute capacity in AWS.

**Project Objective:** Eliminate manual AWS Console provisioning and server configuration by automating the end-to-end lifecycle in a single Ansible playbook ([`create-ec2.yml`](./create-ec2.yml)):
1. Provision an AWS EC2 Security Group (`ansible-apache-sg`) with least-privilege SSH and public HTTP access.
2. Launch an Amazon Linux 2023 `t3.micro` EC2 instance (`ansible-apache-server`) in `ap-south-1`.
3. Dynamically register the new instance's public IP into Ansible's in-memory inventory and verify SSH readiness.
4. Remotely install, enable, and start the Apache HTTP Server (`httpd`) and deploy a custom webpage.

---

## 2. Architecture & Execution Workflow

The automation uses a **two-play architecture** inside [`create-ec2.yml`](./create-ec2.yml), executed from a **RHEL 9** Ansible control node (`root@ansible-server`):

```mermaid
flowchart LR
    subgraph Controller["Ansible Controller (RHEL 9: ansible-server)"]
        PB["ansible-playbook create-ec2.yml"]
        KEY["Private Key:<br/>/root/.ssh/ansible-apache-key.pem"]
    end

    subgraph AWS["AWS Cloud (ap-south-1 / Mumbai)"]
        API["AWS EC2 API<br/>(via Boto3 / Botocore)"]
        SG["Security Group<br/>ansible-apache-sg<br/>(sg-098de637340b0095b)"]
        EC2["EC2 Instance: ansible-apache-server<br/>t3.micro | Amazon Linux 2023<br/>Public IP: 13.233.31.170"]
    end

    User["Browser / End User"]

    PB -- "Play 1 (localhost):<br/>Create SG & Launch EC2" --> API
    API --> SG
    API --> EC2
    SG -. "Attached to" .-> EC2
    PB -- "Play 2 (SSH as ec2-user):<br/>wait_for port 22, install & start httpd,<br/>deploy index.html" --> EC2
    KEY -. "Authenticates" .-> EC2
    User -- "HTTP (TCP 80)" --> EC2
```

1. **Play 1 (`localhost`, `connection: local`):** Calls AWS EC2 APIs via `amazon.aws` modules to create `ansible-apache-sg`, launch `ansible-apache-server`, print the assigned public IP (`13.233.31.170`), add the host dynamically (`ansible.builtin.add_host`), and wait for TCP port `22` (`ansible.builtin.wait_for`).
2. **Play 2 (`apache_servers`, `become: true`):** Connects over SSH as `ec2-user` using `/root/.ssh/ansible-apache-key.pem`, installs `httpd` via `dnf`, enables and starts the `httpd` service, and writes `/var/www/html/index.html`.

---

## 3. Tools & Technologies Used

| Technology | Role in This Project |
| :--- | :--- |
| **Ansible** | Orchestrates both AWS resource provisioning and OS/application configuration (`ansible-core 2.14` observed in execution warning). |
| **AWS EC2** | Hosts the controller (`ansible-server`) and the provisioned web server (`ansible-apache-server`, `t3.micro`) in `ap-south-1`. |
| **RHEL 9** | Operating system of the Ansible control node from which `create-ec2.yml` is executed. |
| **Amazon Linux 2023** | Target AMI (`ami-0fc046003f946a104`) running on the provisioned web server; uses Python 3.9 (`/usr/bin/python3.9`) and `dnf`. |
| **AWS CLI** | Used on the controller for AWS credential configuration and environment validation prior to playbook execution. |
| **Python, Boto3 & Botocore** | Python AWS SDK dependencies required by the `amazon.aws` collection to communicate with AWS EC2 APIs. |
| **SSH** | Secure transport used by Ansible Play 2 (`ec2-user` + `/root/.ssh/ansible-apache-key.pem`) to configure the newly launched EC2 instance. |
| **Apache HTTP Server (`httpd`)** | Web server package installed, enabled at boot, and serving `/var/www/html/index.html` on port `80`. |

---

## 4. Environment Setup, AWS Auth & SSH Key Configuration

- **Controller Prerequisites:** RHEL 9 server with Ansible, `amazon.aws` collection, AWS CLI, Python, `boto3`, and `botocore` installed.
- **AWS Authentication:** The controller requires valid IAM permissions for EC2 and VPC/Security Group operations in `ap-south-1` (configured via AWS CLI credentials/environment or an IAM role). *Note: Pre-execution controller setup commands (`aws configure`, package installs) were not captured in the uploaded screenshots.*
- **SSH Key Pair (`ansible-apache-key`):** The EC2 key pair `ansible-apache-key` is referenced in `create-ec2.yml` (line 12), and its private key is stored on the controller at `/root/.ssh/ansible-apache-key.pem` (line 64) for passwordless `ec2-user` SSH authentication in Play 2.

> Detailed setup commands, authentication notes, and SSH fingerprint handling are documented in **[`DOCUMENTATION.md`](./DOCUMENTATION.md#5-initial-environment-setup-and-prerequisites)**.

---

## 5. Ansible Modules & Playbook Overview

| Module | Play | Purpose in [`create-ec2.yml`](./create-ec2.yml) |
| :--- | :--- | :--- |
| `amazon.aws.ec2_security_group` | Play 1 | Creates `ansible-apache-sg` in `vpc-095a85785428acba9` with SSH (`22` from `3.110.177.94/32`), HTTP (`80` from `0.0.0.0/0`), and all egress allowed; registers `sg`. |
| `amazon.aws.ec2_instance` | Play 1 | Provisions `t3.micro` instance `ansible-apache-server` using `ami-0fc046003f946a104` in `subnet-0cf66e5a08cd5abb1` with a public IP and `wait: true`; registers `ec2`. |
| `ansible.builtin.debug` | Play 1 | Outputs the dynamically assigned public IP (`ec2.instances[0].public_ip_address`) to the console. |
| `ansible.builtin.add_host` | Play 1 | Registers `apache_server` into the in-memory `apache_servers` group with `ansible_host`, `ansible_user: ec2-user`, and the `.pem` key path. |
| `ansible.builtin.wait_for` | Play 1 | Pauses (`delay: 10`, `timeout: 300`) until port `22` accepts TCP connections on the new instance. |
| `ansible.builtin.dnf` | Play 2 | Installs the `httpd` package (`state: present`) on `apache_server` with privilege escalation (`become: true`). |
| `ansible.builtin.service` | Play 2 | Starts `httpd` and sets `enabled: true` so Apache starts automatically on reboot. |
| `ansible.builtin.copy` | Play 2 | Deploys custom HTML content (`<h1>Welcome to Apache Web Server</h1>` and `<p>Deployed using Ansible on AWS EC2</p>`) to `/var/www/html/index.html`. |

> For a complete task-by-task breakdown with line references and parameter explanations, see **[`DOCUMENTATION.md`](./DOCUMENTATION.md#9-task-by-task-playbook-explanation)**.

---

## 6. Execution & Verification (Proof of Work)

### 6.1 Ansible Playbook Execution

Running `ansible-playbook create-ec2.yml` from `[root@ansible-server ~]#` executed both plays sequentially without errors. During the first SSH connection to `13.233.31.170` in `TASK [Install Apache]`, OpenSSH prompted to verify the ED25519 host key fingerprint (`SHA256:G47StmkiBATrydOAwCIbds6mkV90xY8xF8L17aoPkpI`), which was confirmed interactively (`yes`), allowing Play 2 to complete all tasks.

![Figure 1: Ansible Playbook Execution Output](image/Ansible%20Playbook%20Execution%20Output.png)

* **Figure 1 — Ansible Playbook Execution Output (`[root@ansible-server ~]# ansible-playbook create-ec2.yml`):**
  * **Proves:** End-to-end execution succeeded with zero failures or unreachable hosts.
  * **Key Outputs Observed:**
    * Play 1 created the security group (`changed`), launched the EC2 instance (`changed`), printed `"msg": "13.233.31.170"`, added `apache_server` to temporary inventory (`changed`), and verified SSH port `22` (`ok`).
    * Play 2 connected to `13.233.31.170`, discovered `/usr/bin/python3.9`, installed Apache (`changed`), started/enabled `httpd` (`changed`), and created `/var/www/html/index.html` (`changed`).
    * `PLAY RECAP`: `localhost: ok=5 changed=3 unreachable=0 failed=0` and `apache_server: ok=3 changed=3 unreachable=0 failed=0`.

---

### 6.2 AWS Security Group Configuration

![Figure 2: AWS Security Group Configuration](image/AWS%20Security%20Group%20Configuration.png)

* **Figure 2 — AWS Console Security Group View (`sg-098de637340b0095b - ansible-apache-sg`):**
  * **Proves:** `amazon.aws.ec2_security_group` created the security group in `ap-south-1` (`vpc-095a85785428acba9`, description `Allow SSH and HTTP`) with `2` inbound permission entries (TCP port `22` for SSH `sgr-0626caa847d1cb584`, TCP port `80` for HTTP `sgr-0438a028a0479b533`) and `1` outbound permission entry.
  * *Accuracy Note:* The Source CIDR column is scrolled off-screen in this AWS Console capture; in [`create-ec2.yml`](./create-ec2.yml#L22-L31), SSH (`22`) is restricted to `3.110.177.94/32` and HTTP (`80`) is open to `0.0.0.0/0`.

---

### 6.3 Provisioned AWS EC2 Instance Details

![Figure 3: AWS EC2 Instance Detail](image/AWS%20EC2%20Instance%20detail.png)

* **Figure 3 — AWS Console Instance Summary (`i-09485b56f8a192d72` / `ansible-apache-server`):**
  * **Proves:** `amazon.aws.ec2_instance` launched a `t3.micro` instance in `Running` state inside `vpc-095a85785428acba9` / `subnet-0cf66e5a08cd5abb1` (`ap-south-1`), auto-assigned Public IPv4 `13.233.31.170` (matching the Ansible debug output), Private IPv4 `172.31.38.25`, Public DNS `ec2-13-233-31-170.ap-south-1.compute.amazonaws.com`, and `IMDSv2: Required`.

---

### 6.4 Live Apache Web Server Verification

![Figure 4: Apache Web Server Website](image/Apache%20Web%20Server%20Website.png)

* **Figure 4 — Deployed Apache Webpage Output:**
  * **Proves:** The `httpd` service is actively listening on port `80`, security group HTTP ingress is permitting traffic, and `/var/www/html/index.html` renders the exact HTML defined in [`create-ec2.yml`](./create-ec2.yml#L93-L95): **`Welcome to Apache Web Server`** and **`Deployed using Ansible on AWS EC2`**.
  * *Accuracy Note:* The browser address bar is cropped out of this screenshot, so `http://13.233.31.170` is not directly visible inside Figure 4 itself, though `13.233.31.170` is confirmed as the instance's public IP in Figures 1 and 3.

---

## 7. Missing / Uncaptured Evidence Notes

To maintain strict technical accuracy, the following setup steps are part of the documented workflow (confirmed via [`create-ec2.yml`](./create-ec2.yml) and project specs) but do **not** have separate screenshots in [`image/`](./image):
- Controller preparation (`aws configure`, `amazon.aws` collection installation, and `boto3`/`botocore` installation on RHEL 9).
- Creation and placement of `ansible-apache-key` at `/root/.ssh/ansible-apache-key.pem`.
- Security group Source CIDR column (off-screen in Figure 2) and browser URL bar (cropped in Figure 4).

---

## 8. Conclusion & Practical Skills Gained

This project demonstrates end-to-end cloud infrastructure automation using a single idempotent-capable Ansible workflow—bridging **infrastructure provisioning** (AWS Security Groups and EC2 instances) with **OS-level configuration management** (package installation, systemd service management, and web content deployment).

**Key Competencies Demonstrated:**
- Automating AWS EC2 and VPC security group creation with `amazon.aws` modules.
- Chaining cloud provisioning and SSH configuration in one playbook using `register`, `add_host`, and `wait_for`.
- Applying least-privilege network rules (restricting SSH to controller IP `3.110.177.94/32` while exposing HTTP `80`).
- Managing Amazon Linux 2023 packages and services remotely with `dnf`, `service`, and `copy`.

---

## 9. Future Improvements

- **Ansible Roles:** Refactor provisioning and Apache setup into modular roles (`roles/aws_ec2`, `roles/apache_webserver`) for clean separation of concerns.
- **Dynamic Inventory (`amazon.aws.aws_ec2`):** Replace transient `add_host` with an AWS dynamic inventory plugin filtering by EC2 tags for Day-2 management and re-runs.
- **Externalized Variables & Ansible Vault:** Move `vpc_id`, `subnet_id`, `ami_id`, and controller CIDR into `group_vars/` or `vars/main.yml`, and protect sensitive values with Ansible Vault.
- **Non-Interactive SSH Host Key Handling:** Pre-populate `known_hosts` with `ssh-keyscan` or configure `ansible_ssh_common_args` appropriately so CI/CD runs never block on interactive fingerprint confirmation.
- **Production Hardening:** Add HTTPS/TLS (ACM/ALB or Let's Encrypt), restrict outbound egress where appropriate, attach an IAM instance profile if needed, and add health checks/handlers (`notify: Restart httpd`).

---

📖 **Continue to the full technical report:** [`DOCUMENTATION.md`](./DOCUMENTATION.md)
