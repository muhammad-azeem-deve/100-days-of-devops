# Day 90 - Commands

This file contains the commands used during **Day 90 of my 100 Days of DevOps Challenge**.

The objective was to use Ansible to create files on three application servers, keep the ownership as root, and assign specific ACL permissions to users and groups.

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

Check available files:

```bash
ls -l
```

---

# Step 3: Check Inventory

Display the existing Ansible inventory:

```bash
cat inventory
```

---

# Step 4: Create Playbook

Create the required playbook:

```bash
vi playbook.yml
```

Add the following configuration:

```yaml
---
- name: Configure ACL on Application Server 1
  hosts: stapp01
  become: yes

  tasks:
    - name: Create blog.txt with root ownership
      ansible.builtin.copy:
        content: ""
        dest: /opt/finance/blog.txt
        owner: root
        group: root
        mode: '0644'

    - name: Give read permission to tony group
      ansible.posix.acl:
        path: /opt/finance/blog.txt
        entity: tony
        etype: group
        permissions: r
        state: present


- name: Configure ACL on Application Server 2
  hosts: stapp02
  become: yes

  tasks:
    - name: Create story.txt with root ownership
      ansible.builtin.copy:
        content: ""
        dest: /opt/finance/story.txt
        owner: root
        group: root
        mode: '0644'

    - name: Give read and write permission to steve user
      ansible.posix.acl:
        path: /opt/finance/story.txt
        entity: steve
        etype: user
        permissions: rw
        state: present


- name: Configure ACL on Application Server 3
  hosts: stapp03
  become: yes

  tasks:
    - name: Create media.txt with root ownership
      ansible.builtin.copy:
        content: ""
        dest: /opt/finance/media.txt
        owner: root
        group: root
        mode: '0644'

    - name: Give read and write permission to banner group
      ansible.posix.acl:
        path: /opt/finance/media.txt
        entity: banner
        etype: group
        permissions: rw
        state: present
```

**Note:** The host aliases must match the existing inventory file.

---

# Step 5: Validate Playbook Syntax

Check whether the playbook contains valid YAML syntax:

```bash
ansible-playbook -i inventory playbook.yml --syntax-check
```

---

# Step 6: Execute the Playbook

Run the playbook:

```bash
ansible-playbook -i inventory playbook.yml
```

This executes the tasks on all three application servers.

---

# Step 7: Verify File Creation

On Application Server 1:

```bash
ls -l /opt/finance/blog.txt
```

On Application Server 2:

```bash
ls -l /opt/finance/story.txt
```

On Application Server 3:

```bash
ls -l /opt/finance/media.txt
```

---

# Step 8: Verify ACL Permissions

### Application Server 1

```bash
getfacl /opt/finance/blog.txt
```

Required ACL:

```text
group:tony:r--
```

### Application Server 2

```bash
getfacl /opt/finance/story.txt
```

Required ACL:

```text
user:steve:rw-
```

### Application Server 3

```bash
getfacl /opt/finance/media.txt
```

Required ACL:

```text
group:banner:rw-
```

---

# Step 9: Verify All Application Servers Using Ansible

Check the files on all servers:

```bash
ansible all -i inventory -m shell -a "ls -l /opt/finance/"
```

To inspect the ACL of an individual file remotely:

```bash
ansible stapp01 -i inventory -m command -a "getfacl /opt/finance/blog.txt" -b
```

```bash
ansible stapp02 -i inventory -m command -a "getfacl /opt/finance/story.txt" -b
```

```bash
ansible stapp03 -i inventory -m command -a "getfacl /opt/finance/media.txt" -b
```

---

# Understanding Important Ansible Modules

## 1. Copy Module

```yaml
ansible.builtin.copy:
  content: ""
  dest: /opt/finance/blog.txt
  owner: root
  group: root
  mode: '0644'
```

Creates an empty file and sets its ownership and permissions.

## 2. ACL Module

```yaml
ansible.posix.acl:
  path: /opt/finance/blog.txt
  entity: tony
  etype: group
  permissions: r
  state: present
```

Assigns read permission to the `tony` group.

## 3. Become

```yaml
become: yes
```

Runs tasks with elevated privileges.

## 4. ACL Entity Types

```yaml
etype: user
```

Targets a specific user.

```yaml
etype: group
```

Targets a specific group.

---

# Quick Command Summary

```bash
# Verify user
whoami

# Navigate to Ansible directory
cd /home/thor/ansible

# Check inventory
cat inventory

# Create playbook
vi playbook.yml

# Validate playbook
ansible-playbook -i inventory playbook.yml --syntax-check

# Execute playbook
ansible-playbook -i inventory playbook.yml

# Verify files
ansible all -i inventory -m shell -a "ls -l /opt/finance/"

# Verify ACL on Server 1
ansible stapp01 -i inventory -m command -a "getfacl /opt/finance/blog.txt" -b

# Verify ACL on Server 2
ansible stapp02 -i inventory -m command -a "getfacl /opt/finance/story.txt" -b

# Verify ACL on Server 3
ansible stapp03 -i inventory -m command -a "getfacl /opt/finance/media.txt" -b
```

---

# Important Lesson

The most important concept in this challenge was understanding the difference between **file ownership and ACL permissions**.

All three files must remain owned by root, but specific users and groups receive additional permissions.

The important ACL configurations were:

```text
Application Server 1:
Group tony → Read

Application Server 2:
User steve → Read + Write

Application Server 3:
Group banner → Read + Write
```

The main command for completing the challenge was:

```bash
ansible-playbook -i inventory playbook.yml
```

This single command executes the complete configuration across all three application servers.

**Day 90 completed successfully.** 🚀
