# Day 92 - Commands

This file contains the commands and configuration files used during **Day 92 of my 100 Days of DevOps Challenge**.

The objective was to complete the Ansible `httpd` role, create a Jinja2 template, and deploy an HTML file to Application Server 1.

---

# Step 1: Access Ansible Working Directory

```bash
cd ~/ansible
```

List the files:

```bash
ls -la
```

---

# Step 2: Open Ansible Playbook

```bash
vi ~/ansible/playbook.yml
```

Required configuration:

```yaml
---
- name: Configure Apache using httpd role
  hosts: stapp01
  become: yes

  roles:
    - httpd
```

---

# Step 3: Create Templates Directory

```bash
mkdir -p ~/ansible/roles/httpd/templates
```

Verify the directory:

```bash
ls -la ~/ansible/roles/httpd/
```

---

# Step 4: Create Jinja2 Template

Create the template:

```bash
vi ~/ansible/roles/httpd/templates/index.html.j2
```

Add:

```jinja2
This file was created using Ansible on {{ inventory_hostname }}
```

Verify the template:

```bash
cat ~/ansible/roles/httpd/templates/index.html.j2
```

---

# Step 5: Update Role Tasks

Open the role's main task file:

```bash
vi ~/ansible/roles/httpd/tasks/main.yml
```

Add the following task while keeping the existing installation and configuration tasks:

```yaml
- name: Copy Jinja2 template to web server
  template:
    src: index.html.j2
    dest: /var/www/html/index.html
    owner: tony
    group: tony
    mode: '0777'
```

Verify the task file:

```bash
cat ~/ansible/roles/httpd/tasks/main.yml
```

---

# Step 6: Verify Ansible Directory Structure

```bash
tree ~/ansible
```

Expected structure:

```text
ansible/
├── inventory
├── playbook.yml
└── roles/
    └── httpd/
        ├── tasks/
        │   └── main.yml
        └── templates/
            └── index.html.j2
```

---

# Step 7: Run the Ansible Playbook

Move to the Ansible directory:

```bash
cd ~/ansible
```

Execute:

```bash
ansible-playbook -i inventory playbook.yml
```

This executes the `httpd` role on `stapp01`.

---

# Step 8: Verify the Remote Server

Connect to Application Server 1:

```bash
ssh tony@stapp01
```

Check the generated HTML file:

```bash
cat /var/www/html/index.html
```

Expected output:

```text
This file was created using Ansible on stapp01
```

---

# Step 9: Verify File Permissions and Ownership

```bash
ls -l /var/www/html/index.html
```

Expected permissions and ownership:

```text
-rwxrwxrwx ... tony tony ... /var/www/html/index.html
```

---

# Step 10: Return to Ansible Control Server

```bash
exit
```

---

# Quick Command Summary

```bash
# Access Ansible directory
cd ~/ansible

# Open playbook
vi ~/ansible/playbook.yml

# Create templates directory
mkdir -p ~/ansible/roles/httpd/templates

# Create Jinja2 template
vi ~/ansible/roles/httpd/templates/index.html.j2

# Verify template
cat ~/ansible/roles/httpd/templates/index.html.j2

# Open role task file
vi ~/ansible/roles/httpd/tasks/main.yml

# Verify role tasks
cat ~/ansible/roles/httpd/tasks/main.yml

# Run Ansible playbook
ansible-playbook -i inventory playbook.yml

# Connect to App Server 1
ssh tony@stapp01

# Verify generated HTML
cat /var/www/html/index.html

# Verify permissions and ownership
ls -l /var/www/html/index.html
```

---

# Important Configuration Files

## 1. playbook.yml

```yaml
---
- name: Configure Apache using httpd role
  hosts: stapp01
  become: yes

  roles:
    - httpd
```

## 2. index.html.j2

```jinja2
This file was created using Ansible on {{ inventory_hostname }}
```

## 3. tasks/main.yml

```yaml
- name: Copy Jinja2 template to web server
  template:
    src: index.html.j2
    dest: /var/www/html/index.html
    owner: tony
    group: tony
    mode: '0777'
```

---

# Important Lesson

The main purpose of this challenge was to understand how Ansible uses Jinja2 templates to generate dynamic files on remote servers.

The most important variable was:

```jinja2
{{ inventory_hostname }}
```

And the most important Ansible module was:

```yaml
template:
```

The final playbook execution command was:

```bash
ansible-playbook -i inventory playbook.yml
```

Always remember that the playbook should work from scratch. It must install and configure the required software and generate the required files automatically.

**Day 92 completed successfully.** 🚀
