# Day 93 - Commands

This file contains the commands used during **Day 93 of my 100 Days of DevOps Challenge**.

The objective was to use Ansible `when` conditionals to copy different files to three application servers using a single playbook.

---

# Step 1: Access the Ansible Directory

Navigate to the Ansible working directory:

```bash
cd /home/thor/ansible
```

Check the existing files:

```bash
ls -l
```

---

# Step 2: Check Inventory

Display the inventory file:

```bash
cat inventory
```

This file contains the application servers managed by Ansible.

---

# Step 3: Check Source Files

Check the files available on the jump host:

```bash
ls -l /usr/src/dba
```

Required files:

```text
blog.txt
story.txt
media.txt
```

---

# Step 4: Create the Playbook

Create the playbook:

```bash
nano playbook.yml
```

Add the following YAML configuration:

```yaml
---
- name: Copy different files to different application servers
  hosts: all
  become: yes
  gather_facts: yes

  tasks:

    - name: Copy blog.txt to App Server 1
      copy:
        src: /usr/src/dba/blog.txt
        dest: /opt/dba/blog.txt
        owner: tony
        group: tony
        mode: '0644'
      when: ansible_nodename == "stapp01"

    - name: Copy story.txt to App Server 2
      copy:
        src: /usr/src/dba/story.txt
        dest: /opt/dba/story.txt
        owner: steve
        group: steve
        mode: '0644'
      when: ansible_nodename == "stapp02"

    - name: Copy media.txt to App Server 3
      copy:
        src: /usr/src/dba/media.txt
        dest: /opt/dba/media.txt
        owner: banner
        group: banner
        mode: '0644'
      when: ansible_nodename == "stapp03"
```

Save and exit the editor.

---

# Step 5: Understand the Conditional Statements

App Server 1:

```yaml
when: ansible_nodename == "stapp01"
```

App Server 2:

```yaml
when: ansible_nodename == "stapp02"
```

App Server 3:

```yaml
when: ansible_nodename == "stapp03"
```

These conditions make sure that each task executes only on its intended server.

---

# Step 6: Run the Ansible Playbook

Execute the playbook:

```bash
ansible-playbook -i inventory playbook.yml
```

This command runs the playbook against all servers listed in the inventory.

---

# Step 7: Verify App Server 1

Connect to App Server 1:

```bash
ssh tony@stapp01
```

Check the copied file:

```bash
ls -l /opt/dba/blog.txt
```

Expected permission:

```text
-rw-r--r--
```

Expected owner:

```text
tony
```

---

# Step 8: Verify App Server 2

Connect to App Server 2:

```bash
ssh steve@stapp02
```

Check the copied file:

```bash
ls -l /opt/dba/story.txt
```

Expected permission:

```text
-rw-r--r--
```

Expected owner:

```text
steve
```

---

# Step 9: Verify App Server 3

Connect to App Server 3:

```bash
ssh banner@stapp03
```

Check the copied file:

```bash
ls -l /opt/dba/media.txt
```

Expected permission:

```text
-rw-r--r--
```

Expected owner:

```text
banner
```

---

# Step 10: Verify All Servers Using Ansible

You can also verify the destination directories from the jump host:

```bash
ansible all -i inventory -m shell -a "ls -l /opt/dba/"
```

This displays the files available in `/opt/dba` on all managed servers.

---

# Quick Command Summary

```bash
# Navigate to Ansible directory
cd /home/thor/ansible

# Check inventory
cat inventory

# Check source files
ls -l /usr/src/dba

# Create playbook
nano playbook.yml

# Execute playbook
ansible-playbook -i inventory playbook.yml

# Verify App Server 1
ssh tony@stapp01
ls -l /opt/dba/blog.txt

# Verify App Server 2
ssh steve@stapp02
ls -l /opt/dba/story.txt

# Verify App Server 3
ssh banner@stapp03
ls -l /opt/dba/media.txt

# Verify all servers from jump host
ansible all -i inventory -m shell -a "ls -l /opt/dba/"
```

---

# Important Ansible Concepts

## 1. hosts

```yaml
hosts: all
```

Runs the playbook against all servers in the inventory.

## 2. become

```yaml
become: yes
```

Allows Ansible to execute tasks with elevated privileges.

## 3. gather_facts

```yaml
gather_facts: yes
```

Collects information about managed servers, including their hostnames.

## 4. copy

```yaml
copy:
  src: /usr/src/dba/blog.txt
  dest: /opt/dba/blog.txt
```

Copies a file from the jump host to the managed server.

## 5. when

```yaml
when: ansible_nodename == "stapp01"
```

Executes the task only when the condition is true.

---

# Important Lesson

Ansible conditionals allow us to execute different tasks on different servers using a single playbook.

The most important concept in this challenge was:

```yaml
when: ansible_nodename == "stapp01"
```

By using the correct hostname conditions, I successfully copied different files to the required application servers with the correct ownership and permissions.

**Day 93 completed successfully.** 🚀
