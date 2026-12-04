# Day 89 - Commands

This file contains the commands used during **Day 89 of my 100 Days of DevOps Challenge**.

The objective was to use Ansible to install Apache (`httpd`), start its service, and enable it on all application servers.

---

# Step 1: Access the Ansible Directory

Navigate to the Ansible working directory:

```bash
cd /home/thor/ansible
```

---

# Step 2: Check Available Files

List the files in the directory:

```bash
ls -l
```

---

# Step 3: Check the Inventory

Display the existing inventory file:

```bash
cat inventory
```

The inventory contains the application servers managed by Ansible.

---

# Step 4: Create the Playbook

Create the required playbook:

```bash
vi playbook.yml
```

---

# Step 5: Write the Ansible Playbook

Add the following YAML configuration:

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

Save and exit the editor.

---

# Step 6: Verify the Playbook

Check that the playbook exists:

```bash
ls -l playbook.yml
```

Display the playbook contents:

```bash
cat playbook.yml
```

---

# Step 7: Execute the Ansible Playbook

Run the playbook using the existing inventory:

```bash
ansible-playbook -i inventory playbook.yml
```

This command executes the playbook on all hosts defined in the inventory.

---

# Step 8: Verify Apache Service

On an application server, check the Apache service:

```bash
sudo systemctl status httpd
```

Expected status:

```text
Active: active (running)
```

---

# Step 9: Execute the Playbook Again

To understand idempotency, execute the playbook again:

```bash
ansible-playbook -i inventory playbook.yml
```

If the servers are already in the desired state, Ansible should not make unnecessary changes.

---

# Quick Command Summary

```bash
# Navigate to Ansible directory
cd /home/thor/ansible

# List available files
ls -l

# Check inventory
cat inventory

# Create playbook
vi playbook.yml

# Verify playbook
cat playbook.yml

# Execute playbook
ansible-playbook -i inventory playbook.yml

# Verify Apache service on an application server
sudo systemctl status httpd

# Run playbook again to check idempotency
ansible-playbook -i inventory playbook.yml
```

---

# Important Ansible Modules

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

Ensures Apache is running and enabled at system startup.

## 3. become

```yaml
become: yes
```

Allows Ansible to execute tasks with elevated privileges.

---

# Important Ansible Concepts

| Concept | Purpose |
|---------|---------|
| Inventory | Contains target servers |
| Playbook | Contains automation instructions |
| Play | Defines target hosts and tasks |
| Tasks | Individual operations performed by Ansible |
| `become` | Enables privilege escalation |
| `yum` | Installs packages |
| `service` | Manages services |
| Idempotency | Allows safe repeated execution |

---

# Final Playbook Configuration

The most important part of this challenge was the following playbook:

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

The required execution command was:

```bash
ansible-playbook -i inventory playbook.yml
```

---

# Important Lesson

This challenge helped me understand how Ansible can manage multiple servers through a single playbook instead of manually installing and starting services on every server.

The most important concepts were:

- Inventory management.
- Ansible playbooks.
- Privilege escalation.
- Package installation.
- Service management.
- Idempotency.

**Day 89 completed successfully.** 🚀
