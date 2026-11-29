# Day 84 - Copy Data to App Servers using Ansible

## Challenge Overview

This is Day 84 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to **Ansible Automation and File Management**. The Nautilus DevOps team required copying an HTML file from the Jump Server to all three application servers in Stratos DC using Ansible.

The task involved creating an INI inventory file containing the details of all three application servers and writing an Ansible playbook to copy the required file to each server.

### Challenge Requirement

Copy the following file from the Jump Server:

```text
/usr/src/security/index.html
```

To the following destination on all three application servers:

```text
/opt/security/index.html
```

The task required:

1. Creating an Ansible inventory at `/home/thor/ansible/inventory`.
2. Adding all three application servers (`stapp01`, `stapp02`, and `stapp03`) under the `[app_servers]` group.
3. Providing the server IP addresses, SSH usernames, and passwords.
4. Creating an Ansible playbook at `/home/thor/ansible/playbook.yml`.
5. Using the Ansible `copy` module to transfer the file.
6. Using `become: yes` to obtain the required root privileges.
7. Executing the playbook and verifying the copied file on all servers.

---

## Objectives

The objectives of this challenge are:

- Understand Ansible inventory files.
- Create an INI inventory containing multiple application servers.
- Group servers using `[app_servers]`.
- Configure SSH authentication details in the inventory.
- Create an Ansible playbook using YAML.
- Understand how the Ansible `copy` module works.
- Use `become: yes` for privilege escalation.
- Copy files from the Jump Server to multiple remote servers.
- Execute an Ansible playbook using `ansible-playbook`.
- Verify file availability on all application servers.
- Understand how Ansible automates repetitive administrative tasks.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 84 |
| Controller | Jump Server |
| Ansible User | `thor` |
| Inventory | `/home/thor/ansible/inventory` |
| Playbook | `/home/thor/ansible/playbook.yml` |
| Server Group | `app_servers` |
| Application Servers | `stapp01`, `stapp02`, `stapp03` |
| Source File | `/usr/src/security/index.html` |
| Destination | `/opt/security/index.html` |
| Ansible Module | `copy` |
| Privilege Escalation | `become: yes` |
| Status | Completed |

---

# Solution

## Step 1: Access the Jump Server

First, I accessed the Jump Server using the `thor` user.

I verified the current user:

```bash
whoami
```

Expected output:

```text
thor
```

---

## Step 2: Navigate to the Ansible Directory

I navigated to the Ansible working directory:

```bash
cd /home/thor/ansible
```

This directory was used to store the inventory and playbook files.

---

## Step 3: Create the Ansible Inventory

I created an INI inventory file named `inventory`:

```bash
vi inventory
```

I added all three application servers under the `[app_servers]` group.

Inventory configuration:

```ini
[app_servers]
stapp01 ansible_host=<SERVER1_IP> ansible_user=<USERNAME> ansible_password=<PASSWORD>
stapp02 ansible_host=<SERVER2_IP> ansible_user=<USERNAME> ansible_password=<PASSWORD>
stapp03 ansible_host=<SERVER3_IP> ansible_user=<USERNAME> ansible_password=<PASSWORD>
```

The placeholders were replaced with the actual server IP addresses, usernames, and passwords provided by the lab.

### Understanding the Inventory

- `[app_servers]` defines a group containing all application servers.
- `ansible_host` specifies the IP address of each server.
- `ansible_user` specifies the SSH username.
- `ansible_password` specifies the SSH password.

This inventory allowed Ansible to connect to all three servers without manually specifying their connection details during playbook execution.

---

## Step 4: Create the Ansible Playbook

Next, I created the playbook file:

```bash
vi playbook.yml
```

I added the following YAML configuration:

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

### Understanding the Playbook

**1. hosts**

```yaml
hosts: app_servers
```

This specifies that the playbook will execute on all servers belonging to the `app_servers` inventory group.

**2. become**

```yaml
become: yes
```

This enables privilege escalation so that Ansible can perform operations requiring root permissions.

It was necessary because `/opt/security` was root-owned.

**3. copy module**

```yaml
copy:
  src: /usr/src/security/index.html
  dest: /opt/security/index.html
```

The `copy` module transfers the source file from the Jump Server to the specified destination on every application server.

---

## Step 5: Execute the Ansible Playbook

After creating the inventory and playbook, I executed the playbook from the Ansible working directory:

```bash
ansible-playbook -i inventory playbook.yml
```

Here:

- `ansible-playbook` executes the Ansible playbook.
- `-i inventory` specifies the inventory file.
- `playbook.yml` specifies the playbook containing the copy task.

Ansible connected to all three application servers and copied the HTML file.

---

## Step 6: Verify Playbook Execution

After execution, I checked the play recap.

The expected output was similar to:

```text
PLAY RECAP

stapp01 : ok=2 changed=1 unreachable=0 failed=0
stapp02 : ok=2 changed=1 unreachable=0 failed=0
stapp03 : ok=2 changed=1 unreachable=0 failed=0
```

The important results were:

- `changed=1` indicates that the file was copied or updated.
- `failed=0` indicates that no task failed.
- `unreachable=0` indicates that all servers were reachable.

The exact task counts may vary depending on the playbook execution.

---

## Step 7: Verify the Copied File on Application Servers

Finally, I verified that the file existed at the required destination on all three servers.

I used:

```bash
ls -l /opt/security/index.html
```

I performed this verification on:

**Application Server 1:**

```bash
ssh <username>@stapp01
ls -l /opt/security/index.html
```

**Application Server 2:**

```bash
ssh <username>@stapp02
ls -l /opt/security/index.html
```

**Application Server 3:**

```bash
ssh <username>@stapp03
ls -l /opt/security/index.html
```

The file was successfully available on all three application servers.

---

# What I Learned

From this challenge, I learned and practiced:

- How to create an Ansible INI inventory.
- How to organize multiple servers into an inventory group.
- How to configure SSH connection details in an inventory.
- How to create an Ansible playbook using YAML.
- How to use the `copy` module to transfer files.
- How to use `become: yes` for privilege escalation.
- How to execute playbooks using `ansible-playbook`.
- How to automate file distribution across multiple servers.
- How to interpret Ansible play recap results.
- How to verify file availability on remote servers.
- Why Ansible is useful for managing multiple servers efficiently.

# Challenge Status

Day 84 — Completed Successfully ✅

**Automated file distribution across three application servers using Ansible.**

100 Days. 100 Challenges. One DevOps Journey. 🚀

I will continue documenting each challenge.
