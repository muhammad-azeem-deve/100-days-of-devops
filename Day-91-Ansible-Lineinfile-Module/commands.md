# Day 91 - Commands

This file contains the commands used during **Day 91 of my 100 Days of DevOps Challenge by KodeKloud**.

The objective was to configure Apache on all three application servers using Ansible and use the `lineinfile` module to add a welcome message at the beginning of the HTML file.

---

# Step 1: Access the Jump Host

Connect to the Jump Host:

```bash
ssh thor@<jump-host>
```

---

# Step 2: Navigate to Ansible Directory

```bash
cd /home/thor/ansible
```

---

# Step 3: Check Inventory

Display the existing inventory file:

```bash
cat inventory
```

The inventory contains the application servers:

```text
stapp01
stapp02
stapp03
```

---

# Step 4: Create the Playbook

Create the playbook file:

```bash
vi playbook.yml
```

Add the following YAML configuration:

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

Save and exit the file.

---

# Step 5: Execute the Playbook

Run the Ansible playbook using the existing inventory:

```bash
ansible-playbook -i inventory playbook.yml
```

This executes all tasks on:

```text
stapp01
stapp02
stapp03
```

---

# Step 6: Verify HTML File Content

On the application servers, check the HTML file:

```bash
cat /var/www/html/index.html
```

Expected output:

```text
Welcome to Nautilus Group!
This is a Nautilus sample file, created using Ansible!
```

---

# Step 7: Verify File Permissions and Ownership

Run:

```bash
ls -l /var/www/html/index.html
```

Expected output format:

```text
-rw-r--r-- 1 apache apache ... /var/www/html/index.html
```

Required configuration:

```text
Owner       : apache
Group       : apache
Permissions : 0644
```

---

# Step 8: Verify Apache Service

Check Apache service status:

```bash
sudo systemctl status httpd
```

Expected status:

```text
active (running)
```

---

# Important Ansible Modules

## 1. yum Module

Installs Apache:

```yaml
yum:
  name: httpd
  state: present
```

## 2. service Module

Starts and enables Apache:

```yaml
service:
  name: httpd
  state: started
  enabled: yes
```

## 3. copy Module

Creates the HTML file:

```yaml
copy:
  content: "This is a Nautilus sample file, created using Ansible!"
  dest: /var/www/html/index.html
```

## 4. lineinfile Module

Adds the welcome message at the beginning:

```yaml
lineinfile:
  path: /var/www/html/index.html
  line: "Welcome to Nautilus Group!"
  insertbefore: BOF
```

## 5. file Module

Sets ownership and permissions:

```yaml
file:
  path: /var/www/html/index.html
  owner: apache
  group: apache
  mode: '0644'
```

---

# Troubleshooting

During the first attempt, I used:

```yaml
force: false
```

inside the `copy` module.

This prevented Ansible from overwriting an existing destination file.

I removed that option and used the corrected configuration:

```yaml
copy:
  content: "This is a Nautilus sample file, created using Ansible!"
  dest: /var/www/html/index.html
```

Then I executed the playbook again:

```bash
ansible-playbook -i inventory playbook.yml
```

The playbook successfully completed on all three servers.

---

# Quick Command Summary

```bash
# Access Jump Host
ssh thor@<jump-host>

# Navigate to Ansible directory
cd /home/thor/ansible

# Check inventory
cat inventory

# Create playbook
vi playbook.yml

# Execute playbook
ansible-playbook -i inventory playbook.yml

# Verify HTML file content
cat /var/www/html/index.html

# Verify ownership and permissions
ls -l /var/www/html/index.html

# Verify Apache service
sudo systemctl status httpd
```

---

# Important Lesson

The most important part of this challenge was understanding the Ansible `lineinfile` module.

The following configuration:

```yaml
lineinfile:
  path: /var/www/html/index.html
  line: "Welcome to Nautilus Group!"
  insertbefore: BOF
```

inserts the specified line at the beginning of the file.

Another important lesson was that `force: false` in the `copy` module prevents overwriting an existing destination file.

Removing that option allowed the playbook to create the required content correctly.

**Day 91 completed successfully.** 🚀
