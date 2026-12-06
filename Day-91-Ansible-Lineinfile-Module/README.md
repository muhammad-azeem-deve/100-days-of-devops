# Day 91 - Ansible Lineinfile Module

## Challenge Overview

This is Day 91 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to the **Ansible Lineinfile Module** and required configuring an Apache web server across all application servers in the Stratos Datacenter.

The task involved writing a single Ansible playbook named `playbook.yml` on the Jump Host to install Apache, start its service, create an HTML file, add a welcome message at the beginning of the file using the `lineinfile` module, and configure the required file ownership and permissions.

### Challenge Requirement

The Nautilus DevOps team required the following configuration on all three application servers:

- Server 1: `stapp01`
- Server 2: `stapp02`
- Server 3: `stapp03`

The requirements were:

1. Install the Apache `httpd` package.
2. Make sure the Apache service is running.
3. Enable Apache to start automatically at boot.
4. Create `/var/www/html/index.html` containing:

```text
This is a Nautilus sample file, created using Ansible!
```

5. Use the Ansible `lineinfile` module to add the following line at the beginning of the file:

```text
Welcome to Nautilus Group!
```

6. Set the file owner to `apache`.
7. Set the file group to `apache`.
8. Set file permissions to `0644`.

The playbook had to be created in `/home/thor/ansible` on the Jump Host and executed using the existing inventory file.

---

## Objectives

The objectives of this challenge are:

- Access the Jump Host using SSH.
- Navigate to `/home/thor/ansible`.
- Understand and use the existing Ansible inventory.
- Create an Ansible playbook named `playbook.yml`.
- Install Apache on all three application servers.
- Start and enable the Apache service.
- Create an HTML file using the `copy` module.
- Use the `lineinfile` module to insert a line at the beginning of a file.
- Configure file ownership and group using the `file` module.
- Set file permissions to `0644`.
- Execute the playbook using `ansible-playbook`.
- Verify the final configuration on all application servers.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 91 |
| Working Host | Jump Host |
| Working Directory | `/home/thor/ansible` |
| Inventory | `inventory` |
| Playbook | `playbook.yml` |
| Application Servers | `stapp01`, `stapp02`, `stapp03` |
| Web Server | Apache (`httpd`) |
| HTML File | `/var/www/html/index.html` |
| Required Owner | `apache` |
| Required Group | `apache` |
| Required Permissions | `0644` |
| Main Ansible Module | `lineinfile` |
| Status | Completed |

---

# Solution

## Step 1: Access the Jump Host

First, I accessed the Jump Host using SSH as the `thor` user.

```bash
ssh thor@<jump-host>
```

After logging in, I navigated to the Ansible working directory:

```bash
cd /home/thor/ansible
```

---

## Step 2: Check the Inventory File

Before creating the playbook, I checked the existing inventory file:

```bash
cat inventory
```

The inventory contained the three application servers:

- `stapp01`
- `stapp02`
- `stapp03`

I used this existing inventory to execute the playbook on all application servers.

---

## Step 3: Create the Ansible Playbook

I created a playbook named `playbook.yml`:

```bash
vi playbook.yml
```

I added the following configuration:

```yaml
---
- name: Configure Apache Web Server on All App Servers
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

    - name: Create index.html file
      copy:
        content: "This is a Nautilus sample file, created using Ansible!"
        dest: /var/www/html/index.html

    - name: Add welcome message at the beginning
      lineinfile:
        path: /var/www/html/index.html
        line: "Welcome to Nautilus Group!"
        insertbefore: BOF

    - name: Set file ownership and permissions
      file:
        path: /var/www/html/index.html
        owner: apache
        group: apache
        mode: '0644'
```

---

## Step 4: Understand the Playbook Tasks

The playbook contains five main tasks.

### 1. Install Apache

```yaml
- name: Install Apache package
  yum:
    name: httpd
    state: present
```

This task installs Apache (`httpd`) on all application servers.

### 2. Start and Enable Apache

```yaml
- name: Start and enable Apache service
  service:
    name: httpd
    state: started
    enabled: yes
```

This task ensures that Apache is running and automatically starts when the server boots.

### 3. Create the HTML File

```yaml
- name: Create index.html file
  copy:
    content: "This is a Nautilus sample file, created using Ansible!"
    dest: /var/www/html/index.html
```

This task creates the `index.html` file with the required content.

### 4. Add the Welcome Message Using Lineinfile

```yaml
- name: Add welcome message at the beginning
  lineinfile:
    path: /var/www/html/index.html
    line: "Welcome to Nautilus Group!"
    insertbefore: BOF
```

This is the most important task of the challenge.

The `lineinfile` module manages individual lines in a file.

Here:

- `path` specifies the file to modify.
- `line` specifies the text to insert.
- `insertbefore: BOF` inserts the line at the beginning of the file.

### 5. Set Ownership and Permissions

```yaml
- name: Set file ownership and permissions
  file:
    path: /var/www/html/index.html
    owner: apache
    group: apache
    mode: '0644'
```

This task sets:

- Owner: `apache`
- Group: `apache`
- Permissions: `0644`

---

## Step 5: Execute the Ansible Playbook

After creating and saving the playbook, I executed it using the existing inventory file:

```bash
ansible-playbook -i inventory playbook.yml
```

Ansible executed the tasks on all three application servers.

The playbook successfully installed Apache, started its service, created the HTML file, inserted the welcome message, and configured the required ownership and permissions.

---

## Step 6: Verify the HTML File

After successful execution, I verified the HTML file on the application servers:

```bash
cat /var/www/html/index.html
```

The expected output was:

```text
Welcome to Nautilus Group!
This is a Nautilus sample file, created using Ansible!
```

This confirmed that the `lineinfile` module successfully inserted the welcome message at the beginning of the file.

---

## Step 7: Verify File Ownership and Permissions

I checked the file ownership and permissions using:

```bash
ls -l /var/www/html/index.html
```

Expected output format:

```text
-rw-r--r-- 1 apache apache ... /var/www/html/index.html
```

This confirmed:

```text
Owner       : apache
Group       : apache
Permissions : 0644
```

---

## Step 8: Verify Apache Service

I also verified that Apache was running:

```bash
systemctl status httpd
```

The service should show:

```text
active (running)
```

---

# Troubleshooting

During the first attempt, I faced an issue while creating the HTML file.

### Problem: Existing File Was Not Overwritten

Initially, I used the following option inside the `copy` module:

```yaml
force: false
```

The problem was that the destination file already existed.

When `force: false` was used, Ansible did not overwrite the existing file. As a result, the required content was not properly applied.

### Solution

I removed:

```yaml
force: false
```

from the `copy` task.

The corrected task was:

```yaml
- name: Create index.html file
  copy:
    content: "This is a Nautilus sample file, created using Ansible!"
    dest: /var/www/html/index.html
```

After removing `force: false`, the `copy` module could overwrite the existing file with the required content.

I executed the playbook again:

```bash
ansible-playbook -i inventory playbook.yml
```

This time, the playbook completed successfully on all three application servers.

---

# What I Learned

From this challenge, I learned and practiced:

- How to configure multiple Linux servers using Ansible.
- How to use an existing inventory file.
- How to write an Ansible playbook using YAML.
- How to install Apache using the `yum` module.
- How to manage services using the `service` module.
- How to create files using the `copy` module.
- How to use the `lineinfile` module to insert text into a file.
- What `insertbefore: BOF` means.
- How to manage file ownership using the `file` module.
- How to configure file permissions using Ansible.
- How to execute a playbook using `ansible-playbook`.
- How the `force` option affects the Ansible `copy` module.
- How to troubleshoot an Ansible playbook when an existing file is not overwritten.
- How to automate server configuration across multiple application servers.

# Challenge Status

Day 91 — Completed Successfully ✅

**Installed Apache, configured the HTML file, used the Ansible Lineinfile module, and applied the required ownership and permissions across all three application servers.**

100 Days. 100 Challenges. One DevOps Journey. 🚀

I will continue documenting each challenge.
