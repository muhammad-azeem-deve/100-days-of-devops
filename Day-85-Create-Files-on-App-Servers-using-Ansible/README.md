# Day 85 - Create Files on App Servers using Ansible

## Challenge Overview

This is Day 85 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to **Ansible File Management and Automation**. The Nautilus DevOps team wanted to test Ansible's file-handling capabilities by creating a file on all application servers in Stratos DC.

The task required creating an empty file named `data.txt` in the `/usr/src/` directory on all three application servers, setting its permissions to `0777`, and assigning the correct owner and group to each file.

Instead of manually creating the file on every server, I used Ansible inventory and a playbook to automate the entire process.

### Challenge Requirement

Create an empty file at:

```text
/usr/src/data.txt
```

on all three application servers with the following requirements:

- File must be empty.
- File permissions must be `0777`.
- App Server 1 owner and group must be `tony`.
- App Server 2 owner and group must be `steve`.
- App Server 3 owner and group must be `banner`.

The task also required creating an Ansible inventory file and a playbook on the jump host.

---

## Objectives

The objectives of this challenge are:

- Create an Ansible working directory on the jump host.
- Create an INI inventory file.
- Add all three application servers to the inventory.
- Configure SSH connection details for each server.
- Create an Ansible playbook using the `file` module.
- Create an empty file using `state: touch`.
- Set file permissions to `0777`.
- Set the owner and group dynamically using `{{ ansible_user }}`.
- Use `become: yes` to execute tasks with elevated privileges.
- Execute the playbook on all application servers.
- Verify the file, permissions, owner, and group.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 85 |
| Working Server | Jump Host |
| Managed Servers | stapp01, stapp02, stapp03 |
| Automation Tool | Ansible |
| Inventory File | `~/playbook/inventory` |
| Playbook File | `~/playbook/playbook.yml` |
| Ansible Module | `file` |
| Target File | `/usr/src/data.txt` |
| File State | `touch` |
| Permissions | `0777` |
| Owner | `{{ ansible_user }}` |
| Group | `{{ ansible_user }}` |
| Privilege Escalation | `become: yes` |
| Status | Completed |

---

# Solution

## Step 1: Access the Jump Host

First, I accessed the jump host, where Ansible was available.

The jump host was used to manage all three application servers remotely.

I verified the current user using:

```bash
whoami
```

---

## Step 2: Create the Ansible Working Directory

Next, I created a directory named `playbook` in the home directory.

```bash
mkdir -p ~/playbook
```

I accessed the directory:

```bash
cd ~/playbook
```

This directory contained the inventory file and the Ansible playbook.

---

## Step 3: Create the Inventory File

I created an INI inventory file named `inventory`.

```bash
vi inventory
```

I added all three application servers with their connection details:

```ini
[app_servers]
stapp01 ansible_host=<server1-ip> ansible_user=tony
stapp02 ansible_host=<server2-ip> ansible_user=steve
stapp03 ansible_host=<server3-ip> ansible_user=banner
```

**Explanation:**

- `[app_servers]` defines a group of application servers.
- `stapp01`, `stapp02`, and `stapp03` are the inventory hostnames.
- `ansible_host` specifies the actual IP address of each server.
- `ansible_user` specifies the SSH user used to connect to each server.

This inventory allowed Ansible to manage all three servers through one group.

---

## Step 4: Create the Ansible Playbook

Next, I created the playbook file:

```bash
vi playbook.yml
```

I added the following YAML configuration:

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

### Explanation of the Playbook

**1. hosts: app_servers**

```yaml
hosts: app_servers
```

This tells Ansible to execute the playbook on all servers listed in the `app_servers` inventory group.

**2. become: yes**

```yaml
become: yes
```

This allows Ansible to execute the task with elevated privileges using sudo.

It is necessary because `/usr/src/` is a system directory.

**3. file module**

```yaml
file:
```

The Ansible file module manages files and directories on remote servers.

**4. path**

```yaml
path: /usr/src/data.txt
```

Specifies the location and name of the file.

**5. state: touch**

```yaml
state: touch
```

Creates an empty file if it does not exist.

**6. mode**

```yaml
mode: '0777'
```

Gives read, write, and execute permissions to the owner, group, and others.

**7. owner and group**

```yaml
owner: "{{ ansible_user }}"
group: "{{ ansible_user }}"
```

These variables automatically assign the correct owner and group based on the SSH user defined in the inventory.

The result is:

| Server | Owner | Group |
|--------|-------|-------|
| stapp01 | tony | tony |
| stapp02 | steve | steve |
| stapp03 | banner | banner |

This avoids writing separate tasks for each server.

---

## Step 5: Verify the Inventory and Playbook

Before executing the playbook, I checked the files:

```bash
ls -l ~/playbook
```

I also checked the inventory:

```bash
cat inventory
```

And reviewed the playbook:

```bash
cat playbook.yml
```

---

## Step 6: Test Ansible Connectivity

Before running the playbook, I tested the connection to all application servers:

```bash
ansible all -i inventory -m ping
```

This command uses the Ansible ping module to check whether Ansible can communicate with the remote servers.

Successful connectivity should return:

```text
SUCCESS
```

for all three servers.

---

## Step 7: Execute the Ansible Playbook

After confirming connectivity, I executed the playbook:

```bash
ansible-playbook -i inventory playbook.yml
```

Ansible connected to all three application servers and performed the file creation and permission configuration tasks.

The execution completed successfully with:

```text
failed=0
```

on all three servers.

---

## Step 8: Verify the File on App Server 1

I accessed App Server 1:

```bash
ssh tony@stapp01
```

Then verified the file:

```bash
ls -l /usr/src/data.txt
```

Expected result:

```text
-rwxrwxrwx 1 tony tony 0 ... /usr/src/data.txt
```

This confirmed that the file was created with the correct permissions and ownership.

---

## Step 9: Verify the File on App Server 2

I accessed App Server 2:

```bash
ssh steve@stapp02
```

Then checked:

```bash
ls -l /usr/src/data.txt
```

Expected result:

```text
-rwxrwxrwx 1 steve steve 0 ... /usr/src/data.txt
```

This confirmed the correct owner, group, and permissions.

---

## Step 10: Verify the File on App Server 3

I accessed App Server 3:

```bash
ssh banner@stapp03
```

Then checked:

```bash
ls -l /usr/src/data.txt
```

Expected result:

```text
-rwxrwxrwx 1 banner banner 0 ... /usr/src/data.txt
```

This confirmed that the file was created correctly on the third server as well.

---

# Final Verification

The final configuration was successfully applied to all three application servers.

| Server | File | Permissions | Owner | Group |
|--------|------|-------------|-------|-------|
| stapp01 | data.txt | 0777 | tony | tony |
| stapp02 | data.txt | 0777 | steve | steve |
| stapp03 | data.txt | 0777 | banner | banner |

The Ansible playbook execution showed:

```text
failed=0
```

for all three servers.

---

# What I Learned

From this challenge, I learned and practiced:

- How Ansible inventory files work.
- How to create an INI inventory for multiple servers.
- How to manage multiple servers through an inventory group.
- How to write an Ansible playbook using YAML.
- How to use the Ansible `file` module.
- How `state: touch` creates an empty file.
- How to configure Linux file permissions using Ansible.
- How to set permissions to `0777`.
- How to use `owner` and `group` in the Ansible file module.
- How to use the `{{ ansible_user }}` variable dynamically.
- How `become: yes` provides privilege escalation.
- How to test remote connectivity using the Ansible ping module.
- How to execute playbooks using `ansible-playbook`.
- How to verify file ownership and permissions using `ls -l`.
- How Ansible automates repetitive tasks across multiple servers.

# Challenge Status

Day 85 — Completed Successfully ✅

**Created files on all three application servers using Ansible, configured permissions to `0777`, and dynamically assigned the correct owner and group using `{{ ansible_user }}`.**

100 Days. 100 Challenges. One DevOps Journey. 🚀

I will continue documenting each challenge.
