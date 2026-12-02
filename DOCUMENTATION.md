# Automated EC2 Provisioning and Apache Web Server Deployment on AWS Using Ansible

---

## Title Page

| Field | Project Metadata |
| :--- | :--- |
| **Project Title** | Automated EC2 Provisioning and Apache Web Server Deployment on AWS Using Ansible |
| **Author** | Shobhit Yadav |
| **LinkedIn** | [www.linkedin.com/in/raoshobhityadav40](https://www.linkedin.com/in/raoshobhityadav40) |
| **AWS Account Context** | Shobhit Yadav (`701201544261`) |
| **Project Type** | Cloud Infrastructure Automation (Infrastructure as Code & Configuration Management) |
| **AWS Region** | `ap-south-1` (Asia Pacific — Mumbai) |
| **Controller Node** | RHEL 9 EC2 Server (`ansible-server`) |
| **Target Managed Node** | Amazon Linux 2023 EC2 Instance (`ansible-apache-server`, `t3.micro`) |
| **Core Technology Stack** | Ansible (`ansible-core 2.14`), AWS EC2, RHEL 9, Amazon Linux 2023, AWS CLI, Python (`3.9` on target), Boto3 & Botocore, OpenSSH, Apache HTTP Server (`httpd`) |
| **Primary Playbook** | [`create-ec2.yml`](./create-ec2.yml) |
| **Executive Summary** | [`README.md`](./README.md) |

---

## Table of Contents

1. [Title Page](#title-page)
2. [Introduction](#2-introduction)
3. [Project Architecture and Workflow](#3-project-architecture-and-workflow)
4. [Tools and Technologies Used](#4-tools-and-technologies-used)
5. [Initial Environment Setup and Prerequisites](#5-initial-environment-setup-and-prerequisites)
6. [AWS Authentication and Configuration](#6-aws-authentication-and-configuration)
7. [SSH Key-Pair Creation and Configuration](#7-ssh-key-pair-creation-and-configuration)
8. [Ansible Modules Reference](#8-ansible-modules-reference)
9. [Task-by-Task Playbook Explanation](#9-task-by-task-playbook-explanation)
10. [Provisioning, SSH Connectivity, and Apache Configuration Flow](#10-provisioning-ssh-connectivity-and-apache-configuration-flow)
11. [Final Deployment Verification and Screenshot Evidence](#11-final-deployment-verification-and-screenshot-evidence)
12. [Conclusion and Skills Gained](#12-conclusion-and-skills-gained)
13. [Future Enhancements](#13-future-enhancements)

---

## 2. Introduction

### What is Ansible?
**Ansible** is an open-source automation platform for provisioning, configuration management, and application deployment. Unlike agent-based tools (such as Chef or Puppet), Ansible operates **agentlessly**: it runs from a control node and connects to target Linux servers over **SSH**, executing Python-based modules remotely without requiring persistent daemon software on the managed hosts. For cloud infrastructure, Ansible uses collection modules (such as `amazon.aws`) running locally on the control node to interact directly with cloud provider APIs.

### What is AWS EC2?
**Amazon Elastic Compute Cloud (AWS EC2)** is Amazon Web Services' foundational Infrastructure-as-a-Service (IaaS) offering, providing resizable virtual compute instances inside isolated Virtual Private Clouds (VPCs), controlled by Security Groups (stateful virtual firewalls), subnets, IAM roles, and SSH key pairs.

### Project Objective
Manual cloud provisioning via the AWS Management Console followed by manual SSH login and package installation is error-prone, slow, and difficult to reproduce reliably. The objective of this project is to implement a **single, automated, end-to-end Ansible playbook** ([`create-ec2.yml`](./create-ec2.yml)) that:
1. Provisions an AWS VPC Security Group (`ansible-apache-sg`) allowing restricted SSH access and public HTTP access.
2. Launches an Amazon Linux 2023 `t3.micro` EC2 instance (`ansible-apache-server`) in `ap-south-1`.
3. Dynamically captures the newly allocated public IP address (`13.233.31.170`) and registers the host in Ansible's in-memory inventory.
4. Waits until the EC2 instance's SSH daemon is reachable on TCP port `22`.
5. Connects to the instance as `ec2-user` with privilege escalation (`become: true`), installs the Apache HTTP Server (`httpd`), enables and starts the service, and deploys a custom HTML landing page (`/var/www/html/index.html`).

---

## 3. Project Architecture and Workflow

The solution uses a **two-play single-playbook pattern** running from a **RHEL 9** control node (`root@ansible-server`):

```mermaid
flowchart TD
    A["Start: RHEL 9 Controller<br/>ansible-playbook create-ec2.yml"] --> B

    subgraph P1["Play 1: Create EC2 instance and security group (hosts: localhost)"]
        B["Task 1: Create SG 'ansible-apache-sg'<br/>(amazon.aws.ec2_security_group)<br/>TCP 22 from 3.110.177.94/32 | TCP 80 from 0.0.0.0/0"] --> C["Task 2: Launch EC2 'ansible-apache-server'<br/>(amazon.aws.ec2_instance)<br/>t3.micro | ami-0fc046003f946a104 | Public IP"]
        C --> D["Task 3: Print Public IP<br/>(ansible.builtin.debug)<br/>Output: 13.233.31.170"]
        D --> E["Task 4: Register Dynamic Host<br/>(ansible.builtin.add_host)<br/>Group: apache_servers | User: ec2-user"]
        E --> F["Task 5: Wait for SSH Port 22<br/>(ansible.builtin.wait_for)<br/>delay: 10s | timeout: 300s"]
    end

    F --> G

    subgraph P2["Play 2: Install and configure Apache (hosts: apache_servers, become: true)"]
        G["SSH Connection to 13.233.31.170<br/>Key: /root/.ssh/ansible-apache-key.pem"] --> H["Task 1: Install httpd<br/>(ansible.builtin.dnf)"]
        H --> I["Task 2: Start & Enable httpd<br/>(ansible.builtin.service)"]
        I --> J["Task 3: Deploy index.html<br/>(ansible.builtin.copy)<br/>/var/www/html/index.html"]
    end

    J --> K["Verification: HTTP GET http://13.233.31.170<br/>Apache serves custom webpage"]
```

### Architectural Highlights
- **Control Plane vs. Data/Configuration Plane Separation:** Play 1 runs on `localhost` (`connection: local`), translating YAML definitions into HTTPS API calls to AWS EC2 endpoints via `boto3`/`botocore`. Play 2 switches execution context to `apache_servers`, establishing an SSH session to the newly provisioned EC2 instance.
- **No Static Inventory Required:** Because the EC2 instance's public IP is unknown prior to launch, `ansible.builtin.add_host` injects `apache_server` into an ephemeral inventory group mid-run, avoiding the need to manually edit `/etc/ansible/hosts`.
- **Network Security Boundary:** Inbound SSH (TCP `22`) is locked down to the controller's public IP (`3.110.177.94/32`), while HTTP (TCP `80`) is open (`0.0.0.0/0`) so clients can view the hosted webpage.

---

## 4. Tools and Technologies Used

| Tool / Technology | Layer | Specific Details Observed / Used | Purpose in Project |
| :--- | :--- | :--- | :--- |
| **AWS EC2** | Cloud Compute | Region `ap-south-1`, VPC `vpc-095a85785428acba9`, Subnet `subnet-0cf66e5a08cd5abb1`, Instance Type `t3.micro` | Provides the virtual server (`ansible-apache-server`, ID `i-09485b56f8a192d72`) and security group (`sg-098de637340b0095b`). |
| **Ansible** | Automation Engine | `ansible-core 2.14` (referenced in Play 2 Python discovery warning in Figure 1) + `amazon.aws` collection | Declarative orchestration of AWS resource creation and remote Apache configuration. |
| **RHEL 9** | Control Node OS | EC2 controller (`[root@ansible-server ~]#`) | Runs `ansible-playbook`, holds AWS credentials/SDKs and the SSH private key. |
| **Amazon Linux 2023** | Managed Node OS | AMI `ami-0fc046003f946a104`, Python `/usr/bin/python3.9` discovered at runtime | Lightweight AWS-optimized Linux distribution hosting the Apache web server (`ec2-user`). |
| **AWS CLI** | Cloud CLI | Installed on the RHEL 9 controller | Configures local AWS credentials/region (`~/.aws/`) and supports pre-flight AWS verification. |
| **Python, Boto3 & Botocore** | SDK / Runtime | Controller Python + `boto3`/`botocore`; Target Python `/usr/bin/python3.9` | `boto3` and `botocore` power the `amazon.aws` collection on the controller; Python on the target executes Ansible's remote modules. |
| **SSH (OpenSSH)** | Remote Transport | Key pair `ansible-apache-key`, private key `/root/.ssh/ansible-apache-key.pem`, ED25519 host key | Encrypts communication and authenticates `ec2-user` during Play 2 configuration tasks. |
| **Apache HTTP Server** | Web Server | Package & systemd service `httpd`, docroot `/var/www/html/index.html` | Serves the deployed HTML page over TCP port `80`. |

---

## 5. Initial Environment Setup and Prerequisites

> **Accuracy Note:** The uploaded screenshots capture the final playbook execution and AWS Console/browser verification. The controller preparation steps below describe the standard prerequisites required to run [`create-ec2.yml`](./create-ec2.yml) on a RHEL 9 controller; exact package installation outputs and CLI configuration logs from before the playbook run were not captured in the provided screenshots.

### 5.1 Control Node Requirements (RHEL 9)
To execute `create-ec2.yml`, the RHEL 9 control node (`ansible-server`) requires:
1. **Ansible Core (`ansible-core`):** Installed via RHEL package repositories (`dnf install ansible-core`) or Python `pip`. (Figure 1's interpreter warning confirms `ansible-core` `2.14` documentation context.)
2. **Python, Boto3, and Botocore:** Required by all `amazon.aws` modules to sign and issue AWS EC2 API requests (`pip3 install boto3 botocore` or system packages `python3-boto3`).
3. **Ansible AWS Collection (`amazon.aws`):** Provides `amazon.aws.ec2_security_group` and `amazon.aws.ec2_instance` (`ansible-galaxy collection install amazon.aws`).
4. **AWS CLI:** Installed to configure credentials and default region (`ap-south-1`), or verify VPC/subnet/AMI identifiers beforehand.

### 5.2 Target AWS Networking Prerequisites
In [`create-ec2.yml`](./create-ec2.yml#L7-L12), the playbook references pre-existing AWS resources in `ap-south-1`:
- **Region:** `ap-south-1` (Mumbai)
- **VPC ID:** `vpc-095a85785428acba9`
- **Subnet ID:** `subnet-0cf66e5a08cd5abb1` (configured with internet gateway routing so the auto-assigned public IP `13.233.31.170` is reachable via SSH and HTTP)
- **Target AMI ID:** `ami-0fc046003f946a104` (Amazon Linux 2023 in `ap-south-1`)
- **EC2 Key Pair:** `ansible-apache-key`

---

## 6. AWS Authentication and Configuration

To allow `amazon.aws` modules on the RHEL 9 controller (`localhost`) to create Security Groups and launch EC2 instances in AWS account `701201544261`, `boto3` must resolve valid AWS credentials.

### Supported Authentication Mechanisms for Ansible + Boto3
1. **AWS CLI Credential Profiles (`aws configure`):** Stores `aws_access_key_id` and `aws_secret_access_key` in `~/.aws/credentials` and default region (`ap-south-1`) in `~/.aws/config`.
2. **Environment Variables:** Exporting `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_DEFAULT_REGION` in the shell session.
3. **IAM Instance Profile (EC2 Role):** Attaching an IAM role with EC2/VPC permissions directly to the RHEL 9 controller EC2 instance, allowing `boto3` to retrieve temporary STS credentials automatically via IMDS.

> **Missing Evidence Note:** Neither the controller's `~/.aws/credentials` setup nor an IAM role screenshot was included in the uploaded evidence, so the exact authentication method used on `ansible-server` (IAM user keys via `aws configure` vs. an IAM instance profile) is not directly observable from the screenshots. Regardless of method, `create-ec2.yml` explicitly pins `region: ap-south-1` in playbook variables (`create-ec2.yml`, line 8).

### Required IAM Permissions
The authenticating IAM identity must permit:
- `ec2:CreateSecurityGroup`, `ec2:AuthorizeSecurityGroupIngress`, `ec2:AuthorizeSecurityGroupEgress`, `ec2:DescribeSecurityGroups`
- `ec2:RunInstances`, `ec2:DescribeInstances`, `ec2:CreateTags`

---

## 7. SSH Key-Pair Creation and Configuration

Ansible's Play 2 connects to the provisioned Amazon Linux 2023 instance over SSH as `ec2-user`.

### 7.1 Key Pair Reference in Playbook
- **AWS Key Pair Name:** `ansible-apache-key` (`create-ec2.yml`, line 12 and line 43) — injected into the EC2 instance's `~/.ssh/authorized_keys` for `ec2-user` at launch via cloud-init.
- **Controller Private Key Path:** `/root/.ssh/ansible-apache-key.pem` (`create-ec2.yml`, line 64) — passed to `ansible.builtin.add_host` as `ansible_ssh_private_key_file`.

### 7.2 Security & File Permissions
OpenSSH enforces strict file permissions on private keys. On the RHEL 9 controller, the `.pem` key must be readable only by the owner (`root`):
```bash
chmod 400 /root/.ssh/ansible-apache-key.pem
```
*(Note: Pre-run key generation and `chmod` commands were not captured in screenshots; the key path `/root/.ssh/ansible-apache-key.pem` is verified directly in [`create-ec2.yml`](./create-ec2.yml#L64).)*

### 7.3 First-Time SSH Host Key Verification (Observed Behavior)
Because the EC2 instance is newly provisioned with a fresh OS image, its host key is not yet in `/root/.ssh/known_hosts`. As directly visible in **Figure 1**, when Play 2 initiated its first SSH connection (`TASK [Install Apache]`) to `13.233.31.170`, OpenSSH paused for interactive host authenticity confirmation:
```text
The authenticity of host '13.233.31.170 (13.233.31.170)' can't be established.
ED25519 key fingerprint is SHA256:G47StmkiBATrydOAwCIbds6mkV90xY8xF8L17aoPkpI.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? y
Please type 'yes', 'no' or the fingerprint: yes
```
Entering `yes` recorded the ED25519 fingerprint in `known_hosts` and allowed Ansible to proceed with Play 2.

---

## 8. Ansible Modules Reference

Below is a technical breakdown of every Ansible module used in [`create-ec2.yml`](./create-ec2.yml):

| Module | Collection | Play | Functional Role & Key Parameters |
| :--- | :--- | :--- | :--- |
| **`amazon.aws.ec2_security_group`** | `amazon.aws` | Play 1 | Creates/manages VPC Security Groups. Configures `name: ansible-apache-sg`, `description: Allow SSH and HTTP`, `vpc_id`, inbound `rules` (TCP `22` from `3.110.177.94/32`, TCP `80` from `0.0.0.0/0`), and `rules_egress` (all traffic `-1` to `0.0.0.0/0`). Registers `sg` so `sg.group_id` can be passed to EC2 launch. |
| **`amazon.aws.ec2_instance`** | `amazon.aws` | Play 1 | Launches and manages EC2 instances. Configures `name: ansible-apache-server`, `region`, `image_id`, `instance_type: t3.micro`, `key_name`, `vpc_subnet_id`, `security_groups`, `network.assign_public_ip: true`, `wait: true` (`wait_timeout: 600`), and `state: running`. Registers `ec2` with instance metadata including `public_ip_address`. |
| **`ansible.builtin.debug`** | `ansible.builtin` | Play 1 | Prints runtime variables during execution (`msg: "{{ ec2.instances[0].public_ip_address }}"`), providing immediate operator visibility of the newly allocated public IP (`13.233.31.170`). |
| **`ansible.builtin.add_host`** | `ansible.builtin` | Play 1 | Dynamically adds a host (`apache_server`) to an in-memory inventory group (`apache_servers`) during playbook execution, setting connection variables (`ansible_host`, `ansible_user`, `ansible_ssh_private_key_file`). |
| **`ansible.builtin.wait_for`** | `ansible.builtin` | Play 1 | Polls a TCP socket (`host: "{{ ec2.instances[0].public_ip_address }}"`, `port: 22`) after an initial `delay: 10` seconds up to `timeout: 300` seconds, preventing Play 2 from failing while cloud-init and `sshd` finish booting. |
| **`ansible.builtin.dnf`** | `ansible.builtin` | Play 2 | Manages RPM packages using the DNF package manager on Amazon Linux 2023. Installs `name: httpd` with `state: present`. |
| **`ansible.builtin.service`** | `ansible.builtin` | Play 2 | Controls system services (systemd on AL2023). Sets `name: httpd`, `state: started`, and `enabled: true` so Apache runs immediately and survives instance reboots. |
| **`ansible.builtin.copy`** | `ansible.builtin` | Play 2 | Writes inline `content` (or copies local files) to a target path (`dest: /var/www/html/index.html`) on the managed node, deploying the custom HTML page. |

---

## 9. Task-by-Task Playbook Explanation

The complete automation resides in [`create-ec2.yml`](./create-ec2.yml) (95 lines). Below is a task-by-task analysis of both plays.

### Play 1: Provision Infrastructure (`Create EC2 instance and security group`)

```yaml
- name: Create EC2 instance and security group
  hosts: localhost
  connection: local
  gather_facts: false

  vars:
    region: ap-south-1
    vpc_id: vpc-095a85785428acba9
    subnet_id: subnet-0cf66e5a08cd5abb1
    ami_id: ami-0fc046003f946a104
    key_name: ansible-apache-key
```
- **Why `hosts: localhost` and `connection: local`?** AWS provisioning happens via HTTPS API calls from the controller itself, not over SSH to a remote server.
- **Why `gather_facts: false`?** Gathering local OS facts from the controller is unnecessary for AWS API calls and speeds up playbook startup.

#### Task 1.1 — `Create security group` (Lines 15–35)
```yaml
    - name: Create security group
      amazon.aws.ec2_security_group:
        name: ansible-apache-sg
        description: Allow SSH and HTTP
        region: "{{ region }}"
        vpc_id: "{{ vpc_id }}"
        rules:
          - proto: tcp
            ports:
              - 22
            cidr_ip: 3.110.177.94/32
            rule_desc: SSH access
          - proto: tcp
            ports:
              - 80
            cidr_ip: 0.0.0.0/0
            rule_desc: HTTP access
        rules_egress:
          - proto: -1
            cidr_ip: 0.0.0.0/0
      register: sg
```
- **What it does:** Creates (or updates) Security Group `ansible-apache-sg` inside VPC `vpc-095a85785428acba9` and stores the returned details (including `sg.group_id`) in variable `sg`.
- **Why it is required:** EC2 instances need explicit ingress rules for Ansible's SSH connection (port `22`, restricted to controller IP `3.110.177.94/32`) and public web traffic (port `80`, open to `0.0.0.0/0`), plus egress rules so `dnf` can reach Amazon Linux package repositories.

#### Task 1.2 — `Launch EC2 instance` (Lines 37–52)
```yaml
    - name: Launch EC2 instance
      amazon.aws.ec2_instance:
        name: ansible-apache-server
        region: "{{ region }}"
        image_id: "{{ ami_id }}"
        instance_type: t3.micro
        key_name: "{{ key_name }}"
        vpc_subnet_id: "{{ subnet_id }}"
        security_groups:
          - "{{ sg.group_id }}"
        network:
          assign_public_ip: true
        wait: true
        wait_timeout: 600
        state: running
      register: ec2
```
- **What it does:** Provisions `ansible-apache-server` using Amazon Linux 2023 AMI `ami-0fc046003f946a104`, instance type `t3.micro`, key pair `ansible-apache-key`, subnet `subnet-0cf66e5a08cd5abb1`, and the newly created security group `sg.group_id`. Setting `wait: true` blocks until AWS reports the instance is `running`, and `register: ec2` captures the assigned public IP.
- **Why it is required:** Creates the target compute host and ensures its public IP and running state are ready before downstream tasks reference `ec2.instances[0].public_ip_address`.

#### Task 1.3 — `Display public IP` (Lines 54–56)
```yaml
    - name: Display public IP
      ansible.builtin.debug:
        msg: "{{ ec2.instances[0].public_ip_address }}"
```
- **What it does:** Prints the auto-assigned public IPv4 address (`13.233.31.170` in Figure 1) to stdout.
- **Why it is required:** Gives immediate verification of the dynamic IP address for debugging and browser testing.

#### Task 1.4 — `Add EC2 to temporary inventory` (Lines 58–64)
```yaml
    - name: Add EC2 to temporary inventory
      ansible.builtin.add_host:
        name: apache_server
        groups: apache_servers
        ansible_host: "{{ ec2.instances[0].public_ip_address }}"
        ansible_user: ec2-user
        ansible_ssh_private_key_file: /root/.ssh/ansible-apache-key.pem
```
- **What it does:** Registers `apache_server` in group `apache_servers` with its SSH connection parameters in Ansible's in-memory inventory.
- **Why it is required:** Without `add_host`, Play 2 (`hosts: apache_servers`) would find no target hosts because the playbook was invoked without a static inventory file (which is why Ansible prints `[WARNING]: provided hosts list is empty, only localhost is available` at startup).

#### Task 1.5 — `Wait for SSH` (Lines 66–71)
```yaml
    - name: Wait for SSH
      ansible.builtin.wait_for:
        host: "{{ ec2.instances[0].public_ip_address }}"
        port: 22
        delay: 10
        timeout: 300
```
- **What it does:** Waits 10 seconds initially, then polls `13.233.31.170:22` until a TCP connection succeeds (up to 300 seconds).
- **Why it is required:** An EC2 instance reaching `running` state in the AWS API does not mean `sshd` inside the guest OS has finished booting. Polling port `22` prevents Play 2 from failing with `Connection refused` or timeouts.

---

### Play 2: Configure Apache Web Server (`Install and configure Apache`)

```yaml
- name: Install and configure Apache
  hosts: apache_servers
  become: true
  gather_facts: false
```
- **Why `become: true`?** Ansible logs in as unprivileged `ec2-user`, whereas installing packages via `dnf`, managing systemd services, and writing to `/var/www/html/index.html` require `root` privileges via `sudo`.

#### Task 2.1 — `Install Apache` (Lines 79–82)
```yaml
    - name: Install Apache
      ansible.builtin.dnf:
        name: httpd
        state: present
```
- **What it does:** Establishes the SSH connection to `13.233.31.170`, discovers `/usr/bin/python3.9` on Amazon Linux 2023, and installs the `httpd` package.
- **Why it is required:** Installs the Apache HTTP Server binaries, default configuration (`/etc/httpd/`), systemd unit file, and `/var/www/html` document root.

#### Task 2.2 — `Start Apache service` (Lines 84–88)
```yaml
    - name: Start Apache service
      ansible.builtin.service:
        name: httpd
        state: started
        enabled: true
```
- **What it does:** Starts the `httpd` daemon immediately (`state: started`) and enables it on boot (`enabled: true`).
- **Why it is required:** Installing `httpd` on RHEL/Amazon Linux does not start or auto-enable the service by default; without this task, port `80` would remain closed and the webpage unreachable.

#### Task 2.3 — `Create website page` (Lines 90–95)
```yaml
    - name: Create website page
      ansible.builtin.copy:
        dest: /var/www/html/index.html
        content: |
          <h1>Welcome to Apache Web Server</h1>
          <p>Deployed using Ansible on AWS EC2</p>
```
- **What it does:** Writes the two-line HTML document into Apache's default document root `/var/www/html/index.html`.
- **Why it is required:** Replaces the default Apache test page with the custom application landing page verified in Figure 4.

---

## 10. Provisioning, SSH Connectivity, and Apache Configuration Flow

1. **EC2 Provisioning:** Executing `ansible-playbook create-ec2.yml` on `ansible-server` invokes `amazon.aws.ec2_security_group` first, creating `sg-098de637340b0095b` (`ansible-apache-sg`). That group ID (`sg.group_id`) is immediately passed into `amazon.aws.ec2_instance`, launching `i-09485b56f8a192d72` (`ansible-apache-server`) in `ap-south-1` with a public IPv4 address (`13.233.31.170`) and `IMDSv2: Required`.
2. **Establishing SSH Connectivity:** Because Play 1 passes `wait: true` and `assign_public_ip: true`, `ec2.instances[0].public_ip_address` is guaranteed to be populated once Task 2 returns. `add_host` binds `apache_server` to `13.233.31.170` using `ec2-user` and `/root/.ssh/ansible-apache-key.pem`. `wait_for` then confirms TCP port `22` is open (allowed through `ansible-apache-sg` from `3.110.177.94/32`). On the first task of Play 2, OpenSSH verifies the server's ED25519 fingerprint (`SHA256:G47StmkiBATrydOAwCIbds6mkV90xY8xF8L17aoPkpI`) and establishes the encrypted session.
3. **Apache Installation & Configuration:** Over that SSH session, Ansible escalates privileges (`become: true`), discovers Python 3.9 at `/usr/bin/python3.9`, installs `httpd` via `dnf`, enables/starts `httpd` via `systemd`, and deploys `/var/www/html/index.html`.

---

## 11. Final Deployment Verification and Screenshot Evidence

All four project screenshots are preserved unmodified below as primary proof of work.

### 11.1 Ansible Playbook Execution Proof

![Figure 1: Ansible Playbook Execution Output](image/Ansible%20Playbook%20Execution%20Output.png)

* **Figure 1:** Terminal output of `[root@ansible-server ~]# ansible-playbook create-ec2.yml` on the RHEL 9 control node.
* **What This Proves:**
  1. **Play 1 (`Create EC2 instance and security group`)** completed all 5 tasks cleanly:
     - `TASK [Create security group]` → `changed: [localhost]`
     - `TASK [Launch EC2 instance]` → `changed: [localhost]`
     - `TASK [Display public IP]` → `ok: [localhost] => { "msg": "13.233.31.170" }`
     - `TASK [Add EC2 to temporary inventory]` → `changed: [localhost]`
     - `TASK [Wait for SSH]` → `ok: [localhost]`
  2. **Play 2 (`Install and configure Apache`)** established SSH to `13.233.31.170`, verified the ED25519 host key (`SHA256:G47StmkiBATrydOAwCIbds6mkV90xY8xF8L17aoPkpI`) interactively (`yes`), discovered `/usr/bin/python3.9`, and completed all 3 tasks:
     - `TASK [Install Apache]` → `changed: [apache_server]`
     - `TASK [Start Apache service]` → `changed: [apache_server]`
     - `TASK [Create website page]` → `changed: [apache_server]`
  3. **Play Recap:**
     - `apache_server : ok=3 changed=3 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0`
     - `localhost     : ok=5 changed=3 unreachable=0 failed=0 skipped=0 rescued=0 ignored=0`

---

### 11.2 AWS Security Group Verification

![Figure 2: AWS Security Group Configuration](image/AWS%20Security%20Group%20Configuration.png)

* **Figure 2:** AWS EC2 Console view of Security Group `sg-098de637340b0095b - ansible-apache-sg` in `Asia Pacific (Mumbai)` (`ap-south-1`).
* **What This Proves:**
  - Security Group Name: `ansible-apache-sg` | Security Group ID: `sg-098de637340b0095b`
  - Description: `Allow SSH and HTTP` | VPC ID: `vpc-095a85785428acba9` | Owner: `701201544261`
  - Inbound rules count: `2 Permission entries`:
    - `sgr-0626caa847d1cb584` — IPv4 | Type: `SSH` | Protocol: `TCP` | Port range: `22`
    - `sgr-0438a028a0479b533` — IPv4 | Type: `HTTP` | Protocol: `TCP` | Port range: `80`
  - Outbound rules count: `1 Permission entry`.
* **Clarity Note:** The `Source` CIDR column in the AWS Console table is scrolled out of view to the right in this screenshot. Per [`create-ec2.yml`](./create-ec2.yml#L22-L31), SSH (`22`) is configured with `cidr_ip: 3.110.177.94/32` and HTTP (`80`) with `cidr_ip: 0.0.0.0/0`.

---

### 11.3 Provisioned AWS EC2 Instance Verification

![Figure 3: AWS EC2 Instance Detail](image/AWS%20EC2%20Instance%20detail.png)

* **Figure 3:** AWS EC2 Console Instance Summary for `i-09485b56f8a192d72 (ansible-apache-server)` in `Asia Pacific (Mumbai)` (`ap-south-1`).
* **What This Proves:**
  - **Instance ID & Name:** `i-09485b56f8a192d72` (`ansible-apache-server`)
  - **Instance State:** `Running`
  - **Instance Type:** `t3.micro`
  - **Public IPv4 Address / Auto-assigned IP:** `13.233.31.170` (matches Play 1 debug output in Figure 1)
  - **Public DNS:** `ec2-13-233-31-170.ap-south-1.compute.amazonaws.com`
  - **Private IPv4 Address:** `172.31.38.25` (`ip-172-31-38-25.ap-south-1.compute.internal`)
  - **Network Placement:** VPC `vpc-095a85785428acba9`, Subnet `subnet-0cf66e5a08cd5abb1`
  - **Metadata Security:** `IMDSv2: Required`
  - **Instance ARN:** `arn:aws:ec2:ap-south-1:701201544261:instance/i-09485b56f8a192d72`
  - **IAM Role / Elastic IP:** `-` (none attached)

---

### 11.4 Live Apache Web Server Output Verification

![Figure 4: Apache Web Server Website](image/Apache%20Web%20Server%20Website.png)

* **Figure 4:** Web browser rendering the custom HTML page served by Apache HTTP Server (`httpd`).
* **What This Proves:**
  - Apache (`httpd`) is installed, running, listening on TCP port `80`, and permitted by `ansible-apache-sg`.
  - The rendered page displays the exact HTML defined in [`create-ec2.yml`](./create-ec2.yml#L93-L95):
    - Heading (`<h1>`): `Welcome to Apache Web Server`
    - Paragraph (`<p>`): `Deployed using Ansible on AWS EC2`
* **Clarity Note:** The browser address bar is cropped out of Figure 4, so the URL (`http://13.233.31.170`) is not visible inside this screenshot itself; however, `13.233.31.170` is confirmed as the instance's public IP in both Figure 1 and Figure 3.

---

## 12. Conclusion and Skills Gained

This project successfully automated the provisioning of AWS networking and compute infrastructure alongside operating-system and web-server configuration in a single repeatable workflow.

**Practical DevOps Skills Demonstrated:**
- **Cloud Provisioning with Ansible:** Using `amazon.aws.ec2_security_group` and `amazon.aws.ec2_instance` backed by Python `boto3`/`botocore`.
- **Dynamic Host Orchestration:** Bridging cloud creation and OS configuration in one run via `register`, `ansible.builtin.add_host`, and `ansible.builtin.wait_for`.
- **Cross-Distro Linux Automation:** Operating from a RHEL 9 control node to manage an Amazon Linux 2023 target using `dnf`, `systemd` (`service`), and file deployment (`copy`).
- **Network Security Discipline:** Applying least-privilege SSH ingress (`3.110.177.94/32`) alongside public HTTP ingress (`0.0.0.0/0`).
- **End-to-End Verification:** Validating automation outcomes across CLI execution logs, AWS Console resource inspection, and live HTTP browser verification.

---

## 13. Future Enhancements

While [`create-ec2.yml`](./create-ec2.yml) achieves the core automation objective cleanly, the following enhancements would make it production-ready and modular:

1. **Multiple EC2 Instance Provisioning:** Extend the Ansible playbook to launch multiple EC2 instances in a single execution using a configurable instance count, with automated Apache installation and deployment across all instances.
2. **Refactor into Ansible Roles:** Split infrastructure provisioning and web server setup into reusable roles:
   - `roles/ec2_provision` (Security Group + EC2 creation)
   - `roles/apache_webserver` (package install, virtual host config, firewall/handlers, HTML template)
3. **Adopt AWS Dynamic Inventory (`amazon.aws.aws_ec2`):** Replace the ephemeral `add_host` pattern with a `aws_ec2.yml` dynamic inventory plugin filtered by tags (e.g., `tag:Role=webserver`) so separate Day-2 configuration playbooks can target instances reliably without re-running provisioning.
4. **Externalize Variables & Use Ansible Vault:** Move environment-specific IDs (`vpc_id`, `subnet_id`, `ami_id`, `region`, and controller IP `3.110.177.94/32`) into `group_vars/all.yml` or `vars/env.yml`, and encrypt sensitive parameters with `ansible-vault`.
5. **Automate Non-Interactive SSH Host Key Handling:** Eliminate the manual `yes` host-key prompt seen in Figure 1 by pre-populating `known_hosts` via `ssh-keyscan` (or configuring `ansible_ssh_common_args` appropriately for ephemeral build runners) so the playbook is 100% unattended for CI/CD pipelines.
6. **Idempotency Safeguards & Handlers:**
   - Add `exact_count` or explicit `filters` / `tags` on `ec2_instance` to ensure repeated runs never risk duplicate instance launches if naming/lookup behavior changes.
   - Replace inline `copy.content` with a Jinja2 `ansible.builtin.template` (`index.html.j2`) and add a `Restart httpd` handler for future `httpd.conf` changes.
7. **HTTPS, Observability & Cleanup Playbook:** Add TLS termination (via an Application Load Balancer + ACM or Certbot), CloudWatch logs/metrics monitoring, and a companion `terminate-ec2.yml` teardown playbook for cost hygiene.
