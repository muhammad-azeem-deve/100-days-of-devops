# Day 89 - Ansible Manage Services

## Challenge Overview

This is Day 89 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to **Ansible Service Management** and required using Ansible to install and manage the Apache web server (`httpd`) on all application servers in the Nautilus environment.

The task involved creating an Ansible playbook on the Jump Host that installs the `httpd` package, starts the Apache service, and enables it to start automatically after every system reboot.

### Challenge Requirement

Create an Ansible playbook at:

```text
/home/thor/ansible/playbook.yml
```

Use the existing inventory file:

```text
/home/thor/ansible/inventory
```

The playbook must perform the following tasks on all application servers:

1. Install the `httpd` package.
2. Start the `httpd` service.
3. Enable the `httpd` service so that it starts automatically after reboot.

The playbook must be executable by the `thor` user and should work using the following command without any additional arguments:

```bash
ansible-playbook -i inventory playbook.yml
```

---

## Objectives

The objectives of this challenge are:

- Understand Ansible inventory and playbooks.
- Access the Ansible Jump Host as the `thor` user.
- Use the existing inventory file.
- Create an Ansible playbook using YAML.
- Install Apache using the Ansible `yum` module.
- Start and enable Apache using the Ansible `service` module.
- Use privilege escalation with `become`.
- Execute the playbook on all application servers.
- Understand Ansible idempotency.
- Verify that the Apache service is running successfully.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 89 |
| Control Node | Jump Host |
| User | `thor` |
| Application Servers | All servers in inventory |
| Configuration Tool | Ansible |
| Inventory File | `/home/thor/ansible/inventory` |
| Playbook File | `/home/thor/ansible/playbook.yml` |
| Web Server | Apache (`httpd`) |
| Package Module | `yum` |
| Service Module | `service` |
| Privilege Escalation | `become: yes` |
| Status | Completed |

---

# Solution

## Step 1: Access the Ansible Directory

First, I accessed the Ansible working directory on the Jump Host.

```bash
cd /home/thor/ansible
```

I checked the available files:

```bash
ls -l
```

The inventory file was already provided in the directory.

---

## Step 2: Check the Inventory File

I inspected the existing inventory file:

```bash
cat inventory
```

The inventory contains the application servers managed by Ansible.

Ansible uses this inventory to identify the target servers where the playbook should execute.

---

## Step 3: Create the Ansible Playbook

I created the required playbook file:

```bash
vi playbook.yml
```

The playbook contained the following configuration:

```yaml
---
- name: Install and manage Apache web server
  hosts: all
  become: yes

  tasks:
    - name: Install httpd package
      yum:
        name: httpd
        state: present

    - name: Start and enable httpd service
      service:
        name: httpd
        state: started
        enabled: yes
```

After writing the configuration, I saved and exited the file.

---

## Step 4: Understand the Playbook

The playbook contains several important Ansible components.

### 1. hosts: all

```yaml
hosts: all
```

This tells Ansible to execute the playbook on all hosts defined in the inventory.

### 2. become: yes

```yaml
become: yes
```

This enables privilege escalation so Ansible can execute administrative tasks using sudo.

It is necessary because installing packages and managing system services require administrative privileges.

### 3. Install httpd Package

```yaml
- name: Install httpd package
  yum:
    name: httpd
    state: present
```

This task uses the `yum` module to install Apache.

`state: present` ensures that the package is installed.

### 4. Start and Enable httpd Service

```yaml
- name: Start and enable httpd service
  service:
    name: httpd
    state: started
    enabled: yes
```

This task uses the Ansible `service` module.

- `state: started` ensures that Apache is running.
- `enabled: yes` ensures that Apache starts automatically after a reboot.

---

## Step 5: Verify the Playbook File

After creating the playbook, I checked that the file existed:

```bash
ls -l playbook.yml
```

I also reviewed its contents:

```bash
cat playbook.yml
```

This helped ensure that the YAML configuration was written correctly.

---

## Step 6: Execute the Ansible Playbook

Next, I executed the playbook using the exact command required by the challenge:

```bash
ansible-playbook -i inventory playbook.yml
```

Ansible performed the following operations on all application servers:

1. Connected to the target servers.
2. Installed the `httpd` package.
3. Started the Apache service.
4. Enabled the Apache service at system startup.

The playbook execution output was checked to ensure that the tasks completed successfully.

---

## Step 7: Verify Apache Service

After executing the playbook, the Apache service could be verified on the application servers using:

```bash
sudo systemctl status httpd
```

The expected service status was:

```text
Active: active (running)
```

This confirms that the Apache web server is running.

---

## Step 8: Understand Ansible Idempotency

An important concept in this challenge was **Idempotency**.

Idempotency means that running the same Ansible playbook multiple times produces the same desired system state.

For example:

- If `httpd` is already installed, Ansible does not reinstall it unnecessarily.
- If the service is already running, Ansible does not unnecessarily restart it.
- If the service is already enabled, Ansible does not need to change it.

The playbook can safely be executed again:

```bash
ansible-playbook -i inventory playbook.yml
```

On a subsequent run, if everything is already configured correctly, Ansible should report no changes.

---

# What I Learned

From this challenge, I learned and practiced:

- How Ansible automates server administration.
- How to use an inventory file to manage multiple servers.
- How to create Ansible playbooks using YAML.
- How to use `hosts: all` to target all inventory hosts.
- How privilege escalation works using `become: yes`.
- How to install software using the Ansible `yum` module.
- How to manage Linux services using the Ansible `service` module.
- The difference between starting and enabling a service.
- How to execute playbooks using `ansible-playbook`.
- How Ansible idempotency prevents unnecessary changes.
- How automation simplifies installing and managing services across multiple servers.

# Challenge Status

Day 89 — Completed Successfully ✅

**Apache installed, started, and enabled across all application servers using Ansible automation.**

100 Days. 100 Challenges. One DevOps Journey. 🚀

I will continue documenting each challenge.
