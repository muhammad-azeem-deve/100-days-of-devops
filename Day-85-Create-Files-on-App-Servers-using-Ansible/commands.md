# Day 85 - Commands

This file contains the commands used during **Day 85 of my 100 Days of DevOps Challenge**.

The objective was to create an empty file `/usr/src/data.txt` on all three application servers using Ansible, configure permissions to `0777`, and assign the correct owner and group.

---

## Step 1: Verify Current User

```bash
whoami
```

---

## Step 2: Create Ansible Working Directory

```bash
mkdir -p ~/playbook
```

Navigate to the directory:

```bash
cd ~/playbook
```

---

## Step 3: Create Inventory File

```bash
vi inventory
```

Add the following configuration:

```ini
[app_servers]
stapp01 ansible_host=<server1-ip> ansible_user=tony
stapp02 ansible_host=<server2-ip> ansible_user=steve
stapp03 ansible_host=<server3-ip> ansible_user=banner
```

Save and exit.

---

## Step 4: Verify Inventory

```bash
cat inventory
```

Check the inventory hosts:

```bash
ansible-inventory -i inventory --list
```

---

## Step 5: Create Ansible Playbook

```bash
vi playbook.yml
```

Add the following YAML configuration:

```yaml
---
- name: Create files on all application servers
  hosts: app_servers
  become: yes

  tasks:
    - name: Create an empty file with required permissions and ownership
      file:
        path: /usr/src/data.txt
        state: touch
        mode: '0777'
        owner: "{{ ansible_user }}"
        group: "{{ ansible_user }}"
```

Save and exit.

---

## Step 6: Verify Playbook

Display the playbook:

```bash
cat playbook.yml
```

---

## Step 7: Test Ansible Connectivity

Test connectivity with all application servers:

```bash
ansible all -i inventory -m ping
```

Successful output should show:

```text
SUCCESS
```

for all three servers.

---

## Step 8: Execute Ansible Playbook

Run the playbook:

```bash
ansible-playbook -i inventory playbook.yml
```

Check the execution summary.

Expected result:

```text
failed=0
```

for all three application servers.

---

## Step 9: Verify File on App Server 1

Connect to App Server 1:

```bash
ssh tony@stapp01
```

Verify the file:

```bash
ls -l /usr/src/data.txt
```

Expected permissions and ownership:

```text
-rwxrwxrwx 1 tony tony 0 ... /usr/src/data.txt
```

---

## Step 10: Verify File on App Server 2

Connect to App Server 2:

```bash
ssh steve@stapp02
```

Verify the file:

```bash
ls -l /usr/src/data.txt
```

Expected permissions and ownership:

```text
-rwxrwxrwx 1 steve steve 0 ... /usr/src/data.txt
```

---

## Step 11: Verify File on App Server 3

Connect to App Server 3:

```bash
ssh banner@stapp03
```

Verify the file:

```bash
ls -l /usr/src/data.txt
```

Expected permissions and ownership:

```text
-rwxrwxrwx 1 banner banner 0 ... /usr/src/data.txt
```

---

# Quick Command Summary

```bash
# Verify current user
whoami

# Create working directory
mkdir -p ~/playbook

# Navigate to working directory
cd ~/playbook

# Create inventory
vi inventory

# View inventory
cat inventory

# Create playbook
vi playbook.yml

# View playbook
cat playbook.yml

# Test connectivity
ansible all -i inventory -m ping

# Execute playbook
ansible-playbook -i inventory playbook.yml

# Verify App Server 1
ssh tony@stapp01
ls -l /usr/src/data.txt

# Verify App Server 2
ssh steve@stapp02
ls -l /usr/src/data.txt

# Verify App Server 3
ssh banner@stapp03
ls -l /usr/src/data.txt
```

---

# Important Ansible Concepts

## 1. Inventory

```ini
[app_servers]
stapp01 ansible_host=<server1-ip> ansible_user=tony
stapp02 ansible_host=<server2-ip> ansible_user=steve
stapp03 ansible_host=<server3-ip> ansible_user=banner
```

Defines the remote servers and their connection details.

## 2. File Module

```yaml
file:
  path: /usr/src/data.txt
  state: touch
```

Creates an empty file if it does not exist.

## 3. File Permissions

```yaml
mode: '0777'
```

Gives read, write, and execute permissions to everyone.

## 4. Dynamic Owner and Group

```yaml
owner: "{{ ansible_user }}"
group: "{{ ansible_user }}"
```

Automatically uses the SSH username specified for each server in the inventory.

## 5. Privilege Escalation

```yaml
become: yes
```

Allows Ansible to execute tasks with elevated privileges.

---

# Important Lesson

The most important concept I learned in this challenge was using:

```yaml
owner: "{{ ansible_user }}"
group: "{{ ansible_user }}"
```

Instead of writing separate playbooks for each application server, Ansible automatically uses the SSH username defined in the inventory.

This makes the playbook reusable, dynamic, and easier to manage.

The main execution command was:

```bash
ansible-playbook -i inventory playbook.yml
```

**Day 85 completed successfully.** 🚀</WritingBlock
