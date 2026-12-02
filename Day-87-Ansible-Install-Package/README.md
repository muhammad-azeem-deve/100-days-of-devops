# Day 87 - Ansible Install Package

## Challenge Overview

This is Day 87 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to **Ansible Automation and Package Management**. The Nautilus application development team needed SQLite installed on all application servers in the Stratos Datacenter.

Instead of manually installing the package on each server, the task required using Ansible from the Jump Host to automate the installation across all three application servers.

### Challenge Requirement

The task required performing the following operations:

1. Create an Ansible inventory file at `/home/thor/playbook/inventory`.
2. Add all three application servers (`stapp01`, `stapp02`, and `stapp03`) to the inventory.
3. Create an Ansible playbook at `/home/thor/playbook/playbook.yml`.
4. Use Ansible's `yum` module to install the `sqlite` package on all application servers.
5. Make sure the playbook works for the `thor` user on the Jump Host.
6. Verify the solution using:

```bash
ansible-playbook -i inventory playbook.yml
```

---

## Objectives

The objectives of this challenge are:

- Access the Jump Host using the `thor` user.
- Understand Ansible inventory files.
- Add multiple application servers to an inventory.
- Configure remote SSH usernames for each server.
- Create an Ansible playbook using YAML.
- Use the Ansible `yum` module to install SQLite.
- Understand the purpose of `become: yes`.
- Execute an Ansible playbook from the Jump Host.
- Verify successful package installation on all servers.
- Understand how Ansible automates repetitive administrative tasks.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 87 |
| Automation Tool | Ansible |
| Controller | Jump Host |
| Controller User | `thor` |
| Inventory File | `/home/thor/playbook/inventory` |
| Playbook File | `/home/thor/playbook/playbook.yml` |
| Application Servers | `stapp01`, `stapp02`, `stapp03` |
| Package | `sqlite` |
| Ansible Module | `yum` |
| Privilege Escalation | `become: yes` |
| Status | Completed |

---

# Solution

## Step 1: Access the Jump Host

First, I accessed the Jump Host using the `thor` user.

I verified the current user:

```bash
whoami
```

Expected output:

```text
thor
```

---

## Step 2: Create the Playbook Directory

I navigated to the required playbook directory:

```bash
mkdir -p /home/thor/playbook
```

Then:

```bash
cd /home/thor/playbook
```

This directory would contain both the inventory file and the Ansible playbook.

---

## Step 3: Create the Inventory File

Next, I created the inventory file:

```bash
vi inventory
```

I added all three application servers along with their respective SSH usernames:

```ini
[app_servers]
stapp01 ansible_user=tony
stapp02 ansible_user=steve
stapp03 ansible_user=banner
```

### Understanding the Inventory

- `[app_servers]` creates a group named `app_servers`.
- `stapp01` represents Application Server 1.
- `stapp02` represents Application Server 2.
- `stapp03` represents Application Server 3.
- `ansible_user` specifies the SSH username Ansible uses to connect to each server.

After adding the servers, I saved and exited the file.

---

## Step 4: Verify the Inventory File

I checked the inventory file:

```bash
cat inventory
```

Expected content:

```ini
[app_servers]
stapp01 ansible_user=tony
stapp02 ansible_user=steve
stapp03 ansible_user=banner
```

---

## Step 5: Create the Ansible Playbook

Next, I created the required playbook:

```bash
vi playbook.yml
```

I added the following YAML configuration:

```yaml
---
- name: Install SQLite on all application servers
  hosts: app_servers
  become: yes

  tasks:
    - name: Install SQLite package
      yum:
        name: sqlite
        state: present
```

### Understanding the Playbook

**1. name**

```yaml
name: Install SQLite on all application servers
```

Provides a description of the playbook.

**2. hosts**

```yaml
hosts: app_servers
```

Specifies that the playbook will run on all servers inside the `app_servers` inventory group.

**3. become**

```yaml
become: yes
```

Enables privilege escalation so Ansible can perform administrative operations using sudo on the remote servers.

**4. tasks**

```yaml
tasks:
```

Contains the instructions that Ansible needs to execute.

**5. yum module**

```yaml
yum:
  name: sqlite
  state: present
```

Installs the SQLite package and ensures that it is present on all application servers.

---

## Step 6: Verify the Playbook

I checked the contents of the playbook:

```bash
cat playbook.yml
```

I also checked the YAML syntax using:

```bash
ansible-playbook --syntax-check -i inventory playbook.yml
```

Expected output:

```text
playbook: playbook.yml
```

---

## Step 7: Execute the Ansible Playbook

After creating the inventory and playbook, I executed the following command from `/home/thor/playbook`:

```bash
ansible-playbook -i inventory playbook.yml
```

Ansible read the inventory file, connected to all three application servers, and executed the SQLite installation task.

Because `become: yes` was configured in the playbook, Ansible used privilege escalation for the package installation.

---

## Step 8: Verify the Execution

After executing the playbook, I checked the execution output.

The final play recap should show all three application servers:

```text
PLAY RECAP
stapp01 : ok=... changed=... unreachable=0 failed=0
stapp02 : ok=... changed=... unreachable=0 failed=0
stapp03 : ok=... changed=... unreachable=0 failed=0
```

The important verification points were:

- All three servers appeared in the play recap.
- No server was unreachable.
- No task failed.
- SQLite was installed successfully.

---

## Step 9: Verify SQLite Installation

To verify that SQLite was installed, I could check the package on each application server:

```bash
rpm -q sqlite
```

Alternatively, Ansible can check all servers from the Jump Host:

```bash
ansible app_servers -i inventory -m command -a "rpm -q sqlite"
```

This confirms the package installation on the remote servers.

---

# Important Ansible Concepts

## 1. Inventory

An inventory file contains the IP addresses or hostnames of the servers managed by Ansible.

Example:

```ini
[app_servers]
stapp01
stapp02
stapp03
```

## 2. Playbook

An Ansible playbook is a YAML file containing automation instructions.

Example:

```yaml
- name: Install SQLite
  hosts: app_servers
  become: yes
```

## 3. Yum Module

The `yum` module is used to manage packages on supported Linux distributions.

Example:

```yaml
yum:
  name: sqlite
  state: present
```

## 4. Become

The `become` directive allows Ansible to execute tasks with elevated privileges.

```yaml
become: yes
```

---

# What I Learned

From this challenge, I learned and practiced:

- How to use Ansible for package management.
- How to create and configure an inventory file.
- How to manage multiple Linux servers through Ansible.
- How to specify different SSH usernames using `ansible_user`.
- How to write an Ansible playbook using YAML.
- How to use the `yum` module to install packages.
- How to use `become: yes` for privilege escalation.
- How to execute playbooks using `ansible-playbook`.
- How to validate YAML playbook syntax.
- How to verify package installation across multiple servers.
- How Ansible reduces manual work through automation.

# Challenge Status

Day 87 — Completed Successfully ✅

**Automated SQLite installation on three application servers using Ansible.**

100 Days. 100 Challenges. One DevOps Journey. 🚀

I will continue documenting each challenge.
