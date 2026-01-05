# SSH Remote Server Setup

## Project Overview
This project demonstrates the setup of a remote Linux server and the configuration of secure SSH access using asymmetric encryption keys. The goal was to disable password-based login (implicitly, by using keys) and streamline the connection process using a local SSH configuration file.

## Prerequisites
* **Cloud Provider:** AWS EC2
* **Operating System:** Ubuntu 22.04 LTS
* **Local Machine:** macOS / Linux Terminal

## Steps Taken

### 1. Server Provisioning
I launched an Ubuntu instance on AWS EC2. I ensured that the Security Group allowed inbound traffic on **Port 22 (SSH)** so I could connect to it.

### 2. SSH Key Generation
Instead of using a root password, I generated a secure SSH key pair on my local machine.
* **Command used:** `ssh-keygen -t rsa -b 4096`
* **Key Name:** `linux_test_key`
* **Location:** Keys were stored in the `~/.ssh/` directory to ensure security.

### 3. Key Installation
To authorize my access, I manually installed the public key onto the server:
1.  Connected to the server using the default credentials.
2.  Created the `~/.ssh` directory and the `authorized_keys` file.
3.  Copied the content of my local `linux_test_key.pub` and pasted it into `~/.ssh/authorized_keys` on the server.
4.  **Security Permissions:** I ran `chmod 600 ~/.ssh/authorized_keys` and `chmod 700 ~/.ssh` to restrict access to the file owner.

### 4. Local Configuration (SSH Config)
To avoid typing the IP address and key path every time, I configured an alias in my local `~/.ssh/config` file.

**Configuration Setup:**
```text
Host myServer
    HostName ec2-51-20-182-13.eu-north-1.compute.amazonaws.com
    User ubuntu
    IdentityFile ~/.ssh/linux_test_key
