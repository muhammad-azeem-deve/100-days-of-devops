# Day 88 - Ansible Blockinfile Module

## Challenge Overview

This is Day 88 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to the **Ansible Blockinfile Module** and required configuring a basic Apache web server on all application servers in the Stratos Datacenter.

The task involved installing Apache (`httpd`), ensuring that its service was running, and using the Ansible `blockinfile` module to add a welcome message containing three specific lines to the `/var/www/html/index.html` file.

Additionally, the file needed to have the correct ownership and permissions.

### Challenge Requirement

Create an Ansible playbook named `playbook.yml` inside:

```text
/home/thor/ansible
```

Use the existing `inventory` file to perform the following tasks on all application servers:

1. Install the Apache (`httpd`) package.
2. Make sure the Apache service is running.
3. Enable the Apache service at system boot.
4. Use the `blockinfile` module to add the required welcome messages to `/var/www/html/index.html`.
5. Keep the default Ansible block markers unchanged.
6. Set the file owner to `apache`.
7. Set the file group to `apache`.
8. Set file permissions to `0777`.

The playbook must execute using:

```bash
ansible-playbook -i inventory playbook.yml
```

---

## Objectives

The objectives of this challenge are:

- Understand the Ansible Blockinfile module.
- Create an Ansible playbook on the Jump Server.
- Use the existing Ansible inventory file.
- Install Apache on all application servers.
- Start and enable the Apache service.
- Add multiple lines to a file using `blockinfile`.
- Understand the default Ansible block markers.
- Set file ownership using Ansible.
- Configure file permissions using Ansible.
- Execute the playbook without additional command-line arguments.
- Verify the configuration on the application servers.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 88 |
| Topic | Ansible Blockinfile Module |
| Working Server | Jump Server |
| User | `thor` |
| Working Directory | `/home/thor/ansible` |
| Inventory File | `inventory` |
| Playbook File | `playbook.yml` |
| Package | `httpd` |
| Service | `httpd` |
| Target File | `/var/www/html/index.html` |
| File Owner | `apache` |
| File Group | `apache` |
| File Permissions | `0777` |
| Status | Completed |

---

# Solution

## Step 1: Access the Ansible Directory

First, I accessed the Ansible working directory on the Jump Server.

```bash
cd /home/thor/ansible
```

I checked the existing files:

```bash
ls -l
```

The directory already contained the `inventory` file, which was required for executing the playbook.

---

## Step 2: Create the Ansible Playbook

I created a new file named `playbook.yml`:

```bash
vi playbook.yml
```

I added the following Ansible configuration:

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

---

## Step 3: Understand the Playbook Configuration

### 1. Target Hosts

```yaml
hosts: all
become: yes
```

- `hosts: all` executes the playbook on all hosts defined in the inventory.
- `become: yes` allows Ansible to execute tasks with elevated privileges.

### 2. Install Apache

```yaml
yum:
  name: httpd
  state: present
```

This task installs Apache on all application servers if it is not already installed.

### 3. Start and Enable Apache

```yaml
service:
  name: httpd
  state: started
  enabled: yes
```

This ensures that the Apache service is running and automatically starts after a system reboot.

### 4. Use the Blockinfile Module

```yaml
blockinfile:
  path: /var/www/html/index.html
  create: yes
  block: |
    Welcome to XfusionCorp!
    This is Nautilus sample file, created using Ansible!
    Please do not modify this file manually!
```

The `blockinfile` module inserts multiple lines into the specified file.

The `create: yes` option ensures that the file is created if it does not already exist.

Ansible automatically adds its default markers:

```text
# BEGIN ANSIBLE MANAGED BLOCK
Welcome to XfusionCorp!
This is Nautilus sample file, created using Ansible!
Please do not modify this file manually!
# END ANSIBLE MANAGED BLOCK
```

The default markers were left unchanged as required by the challenge.

### 5. Set File Ownership and Permissions

```yaml
owner: apache
group: apache
mode: '0777'
```

These settings ensure:

- Owner: `apache`
- Group: `apache`
- Permissions: `0777`

The `0777` permission allows read, write, and execute access to the owner, group, and others.

---

## Step 4: Execute the Ansible Playbook

After saving the playbook, I executed it using the exact command mentioned in the challenge:

```bash
ansible-playbook -i inventory playbook.yml
```

Ansible used the existing inventory file to identify the target application servers and execute all tasks.

The playbook performed the following operations:

1. Installed Apache.
2. Started and enabled the Apache service.
3. Created or updated the `index.html` file.
4. Added the three welcome messages.
5. Set the required owner, group, and permissions.

---

## Step 5: Verify Apache Service

After executing the playbook, I verified that Apache was running on the application servers.

```bash
sudo systemctl status httpd
```

The service should show:

```text
Active: active (running)
```

---

## Step 6: Verify the Welcome Message

I checked the HTML file:

```bash
cat /var/www/html/index.html
```

The file should contain:

```text
# BEGIN ANSIBLE MANAGED BLOCK
Welcome to XfusionCorp!
This is Nautilus sample file, created using Ansible!
Please do not modify this file manually!
# END ANSIBLE MANAGED BLOCK
```

---

## Step 7: Verify File Ownership and Permissions

Finally, I checked the file details:

```bash
ls -l /var/www/html/index.html
```

Expected file details:

```text
-rwxrwxrwx apache apache
```

This confirms that the file has the required permissions and ownership.

---

# What I Learned

From this challenge, I learned and practiced:

- How to create and execute Ansible playbooks.
- How to use an existing inventory file.
- How to target multiple servers using `hosts: all`.
- How to use `become: yes` for privilege escalation.
- How to install Apache using the Ansible `yum` module.
- How to manage services using the Ansible `service` module.
- How to start and enable Apache using Ansible.
- How to use the `blockinfile` module to insert multiple lines into a file.
- How Ansible automatically manages block markers.
- How to set file ownership using `owner` and `group`.
- How to configure file permissions using `mode`.
- How to execute a playbook using `ansible-playbook`.
- How Ansible helps automate configuration across multiple servers.

# Challenge Status

Day 88 — Completed Successfully ✅

**Apache Web Server configured on all application servers using Ansible Blockinfile module.**

100 Days. 100 Challenges. One DevOps Journey. 🚀

I will continue documenting each challenge.
