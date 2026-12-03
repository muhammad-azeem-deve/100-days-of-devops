# Day 88 - Commands

This file contains the commands used during **Day 88 of my 100 Days of DevOps Challenge**.

The objective was to configure Apache on all application servers using Ansible and the `blockinfile` module.

---

# Step 1: Access Ansible Directory

Move to the Ansible working directory:

```bash
cd /home/thor/ansible
```

Check the existing files:

```bash
ls -l
```

---

# Step 2: Check Inventory File

Display the existing inventory:

```bash
cat inventory
```

---

# Step 3: Create playbook.yml

Create the playbook:

```bash
vi playbook.yml
```

Add the following configuration:

```yaml
---
- name: Configure Apache Web Server on App Servers
  hosts: all
  become: yes

  tasks:
    - name: Install Apache package
      yum:
        name: httpd
        state: present

    - name: Start and enable Apache service
      service:
        name: httpd
        state: started
        enabled: yes

    - name: Add welcome message to index.html
      blockinfile:
        path: /var/www/html/index.html
        create: yes
        block: |
          Welcome to XfusionCorp!
          This is Nautilus sample file, created using Ansible!
          Please do not modify this file manually!
        owner: apache
        group: apache
        mode: '0777'
```

Save and exit:

```text
Esc
:wq
Enter
```

---

# Step 4: Verify the Playbook

Display the playbook:

```bash
cat playbook.yml
```

---

# Step 5: Execute the Playbook

Run the playbook using the existing inventory:

```bash
ansible-playbook -i inventory playbook.yml
```

This executes the tasks on all hosts in the inventory.

---

# Step 6: Verify Apache Service

On an application server, check the Apache service:

```bash
sudo systemctl status httpd
```

Expected status:

```text
active (running)
```

---

# Step 7: Verify index.html

Display the contents of the welcome page:

```bash
cat /var/www/html/index.html
```

Expected content:

```text
# BEGIN ANSIBLE MANAGED BLOCK
Welcome to XfusionCorp!
This is Nautilus sample file, created using Ansible!
Please do not modify this file manually!
# END ANSIBLE MANAGED BLOCK
```

---

# Step 8: Verify File Ownership and Permissions

Check the file details:

```bash
ls -l /var/www/html/index.html
```

Expected ownership and permissions:

```text
-rwxrwxrwx apache apache
```

---

# Understanding Important Ansible Modules

## 1. yum Module

```yaml
yum:
  name: httpd
  state: present
```

Installs Apache if it is not already installed.

## 2. service Module

```yaml
service:
  name: httpd
  state: started
  enabled: yes
```

Starts Apache and enables it at system boot.

## 3. blockinfile Module

```yaml
blockinfile:
  path: /var/www/html/index.html
  create: yes
  block: |
    Welcome to XfusionCorp!
    This is Nautilus sample file, created using Ansible!
    Please do not modify this file manually!
```

Adds the specified multiple-line block to the file.

## 4. File Ownership and Permissions

```yaml
owner: apache
group: apache
mode: '0777'
```

Sets the file owner, group, and permissions.

---

# Quick Command Summary

```bash
# Navigate to Ansible directory
cd /home/thor/ansible

# Check existing inventory
ls -l

# View inventory
cat inventory

# Create playbook
vi playbook.yml

# View playbook
cat playbook.yml

# Execute playbook
ansible-playbook -i inventory playbook.yml
```

## Verification Commands

Run these commands on the application servers:

```bash
# Check Apache service
sudo systemctl status httpd

# Check welcome page
cat /var/www/html/index.html

# Check ownership and permissions
ls -l /var/www/html/index.html
```

---

# Important Ansible Concepts

| Command / Module | Purpose |
|---|---|
| `ansible-playbook` | Executes an Ansible playbook |
| `yum` | Installs packages |
| `service` | Manages system services |
| `blockinfile` | Inserts or updates a block of text |
| `become: yes` | Enables privilege escalation |
| `owner` | Sets file ownership |
| `group` | Sets file group |
| `mode` | Sets file permissions |

---

# Important Lesson

The main concept of Day 88 was the **Ansible Blockinfile Module**.

Unlike manually editing a file, `blockinfile` allows us to automatically insert and manage multiple lines in a file.

The most important part of this challenge was:

```yaml
blockinfile:
  path: /var/www/html/index.html
  create: yes
  block: |
    Welcome to XfusionCorp!
    This is Nautilus sample file, created using Ansible!
    Please do not modify this file manually!
```

The final playbook was executed using:

```bash
ansible-playbook -i inventory playbook.yml
```

This automated Apache installation, service management, welcome page configuration, and file permission management across all application servers.

**Day 88 completed successfully.** 🚀
