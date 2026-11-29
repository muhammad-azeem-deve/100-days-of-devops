# Day 84 - Commands

This file contains the commands and configuration files used during **Day 84 of my 100 Days of DevOps Challenge**.

The objective was to copy `/usr/src/security/index.html` from the Jump Server to `/opt/security/index.html` on all three application servers using Ansible.

---

# Step 1: Verify Current User

Check the current logged-in user:

```bash
whoami
```

Expected output:

```text
thor
```

---

# Step 2: Navigate to Ansible Directory

```bash
cd /home/thor/ansible
```

Check the current directory:

```bash
pwd
```

Expected output:

```text
/home/thor/ansible
```

---

# Step 3: Create Inventory File

Create the inventory file:

```bash
vi inventory
```

Add the following configuration:

```ini
[app_servers]
stapp01 ansible_host=<SERVER1_IP> ansible_user=<USERNAME> ansible_password=<PASSWORD>
stapp02 ansible_host=<SERVER2_IP> ansible_user=<USERNAME> ansible_password=<PASSWORD>
stapp03 ansible_host=<SERVER3_IP> ansible_user=<USERNAME> ansible_password=<PASSWORD>
```

Replace the placeholders with the actual connection details provided by the lab.

Save and exit the file.

---

# Step 4: Verify Inventory

Display the inventory file:

```bash
cat inventory
```

Check the servers recognized by Ansible:

```bash
ansible -i inventory app_servers --list-hosts
```

Expected servers:

```text
stapp01
stapp02
stapp03
```

---

# Step 5: Create Ansible Playbook

Create the playbook:

```bash
vi playbook.yml
```

Add the following YAML configuration:

```yaml
---
- name: Copy file to all application servers
  hosts: app_servers
  become: yes

  tasks:
    - name: Copy index.html to application servers
      copy:
        src: /usr/src/security/index.html
        dest: /opt/security/index.html
```

Save and exit the file.

---

# Step 6: Verify Playbook

Display the playbook:

```bash
cat playbook.yml
```

Check the YAML syntax:

```bash
ansible-playbook --syntax-check -i inventory playbook.yml
```

---

# Step 7: Execute Ansible Playbook

Run the playbook:

```bash
ansible-playbook -i inventory playbook.yml
```

This executes the copy task on all three application servers.

---

# Step 8: Check Playbook Execution Results

Check the final play recap.

Expected output example:

```text
PLAY RECAP

stapp01 : ok=2 changed=1 unreachable=0 failed=0
stapp02 : ok=2 changed=1 unreachable=0 failed=0
stapp03 : ok=2 changed=1 unreachable=0 failed=0
```

Important values:

```text
changed=1
failed=0
unreachable=0
```

---

# Step 9: Verify File on Server 1

Connect to Application Server 1:

```bash
ssh <username>@stapp01
```

Verify the copied file:

```bash
ls -l /opt/security/index.html
```

---

# Step 10: Verify File on Server 2

Connect to Application Server 2:

```bash
ssh <username>@stapp02
```

Verify the copied file:

```bash
ls -l /opt/security/index.html
```

---

# Step 11: Verify File on Server 3

Connect to Application Server 3:

```bash
ssh <username>@stapp03
```

Verify the copied file:

```bash
ls -l /opt/security/index.html
```

---

# Quick Command Summary

```bash
# Verify current user
whoami

# Navigate to Ansible directory
cd /home/thor/ansible

# Create inventory
vi inventory

# Verify inventory
cat inventory

# List inventory hosts
ansible -i inventory app_servers --list-hosts

# Create playbook
vi playbook.yml

# Verify playbook
cat playbook.yml

# Check playbook syntax
ansible-playbook --syntax-check -i inventory playbook.yml

# Execute playbook
ansible-playbook -i inventory playbook.yml

# Verify file on application servers
ls -l /opt/security/index.html
```

---

# Important Ansible Configuration

## Inventory File

Location:

```text
/home/thor/ansible/inventory
```

Group:

```ini
[app_servers]
```

Contains all three application servers and their SSH connection details.

## Playbook File

Location:

```text
/home/thor/ansible/playbook.yml
```

Main configuration:

```yaml
hosts: app_servers
become: yes
```

Copy configuration:

```yaml
copy:
  src: /usr/src/security/index.html
  dest: /opt/security/index.html
```

---

# Important Lesson

Ansible makes it possible to perform the same task on multiple servers without connecting to each server manually.

For this challenge:

- The **inventory** defined which servers Ansible should manage.
- The **playbook** defined what task Ansible should perform.
- The **copy module** transferred the HTML file.
- `become: yes` provided the required elevated privileges.

The most important execution command was:

```bash
ansible-playbook -i inventory playbook.yml
```

After successful execution, I verified that `index.html` existed in `/opt/security/` on all three application servers.

**Day 84 completed successfully.** 🚀
