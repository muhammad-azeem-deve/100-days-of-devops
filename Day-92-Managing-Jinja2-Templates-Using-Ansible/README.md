# Day 92 - Managing Jinja2 Templates Using Ansible

## Challenge Overview

This is Day 92 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to **Ansible Roles and Jinja2 Templates**. The task required completing an existing Ansible role to install and configure `httpd` on **Application Server 1 (`stapp01`)**.

The objective was to update the Ansible playbook, create a Jinja2 template, and configure the role to copy the generated HTML file to the Apache web directory with the required ownership and permissions.

### Challenge Requirement

Complete the existing Ansible `httpd` role and configure it to work on Application Server 1.

The task required:

- Update `~/ansible/playbook.yml` to execute the `httpd` role on `stapp01`.
- Create a Jinja2 template named `index.html.j2`.
- Use the `inventory_hostname` variable instead of hardcoding the server name.
- Add a task in `roles/httpd/tasks/main.yml` to copy the template.
- Copy the generated file to `/var/www/html/index.html`.
- Set file permissions to `0777`.
- Set the file owner and group to `tony`.
- Make sure the playbook works from scratch when executed by the validator.

The required template content was:

```jinja2
This file was created using Ansible on {{ inventory_hostname }}
```

---

## Objectives

The objectives of this challenge are:

- Understand Ansible Roles and their directory structure.
- Configure an Ansible playbook to execute a specific role.
- Create and manage Jinja2 templates.
- Understand the use of the `inventory_hostname` variable.
- Use the Ansible `template` module.
- Copy generated HTML files to remote servers.
- Configure file ownership using `owner` and `group`.
- Set file permissions using `mode`.
- Execute an Ansible playbook using an inventory file.
- Verify the generated HTML file on the remote server.
- Understand why automation must work from scratch.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 92 |
| Configuration Tool | Ansible |
| Role | `httpd` |
| Target Server | App Server 1 |
| Hostname | `stapp01` |
| Remote User | `tony` |
| Template | `index.html.j2` |
| Template Variable | `inventory_hostname` |
| Destination | `/var/www/html/index.html` |
| Owner | `tony` |
| Group | `tony` |
| Permissions | `0777` |
| Status | Completed |

---

# Solution

## Step 1: Access the Ansible Working Directory

First, I accessed the Ansible working directory:

```bash
cd ~/ansible
```

Then I checked the available files and directories:

```bash
ls -la
```

The directory contained the Ansible playbook, inventory file, and existing role structure.

---

## Step 2: Update the Ansible Playbook

I opened the playbook:

```bash
vi ~/ansible/playbook.yml
```

I configured the playbook to target Application Server 1 and execute the existing `httpd` role.

The updated `playbook.yml` was:

```yaml
---
- name: Configure Apache using httpd role
  hosts: stapp01
  become: yes

  roles:
    - httpd
```

Here:

- `hosts: stapp01` specifies the target server.
- `become: yes` enables privilege escalation.
- `roles: - httpd` executes the existing `httpd` role.

I saved and exited the file.

---

## Step 3: Create the Templates Directory

Next, I created the `templates` directory inside the existing `httpd` role.

I used:

```bash
mkdir -p ~/ansible/roles/httpd/templates
```

This directory stores Jinja2 templates used by the Ansible role.

---

## Step 4: Create the Jinja2 Template

I created a template named `index.html.j2`:

```bash
vi ~/ansible/roles/httpd/templates/index.html.j2
```

I added the following content:

```jinja2
This file was created using Ansible on {{ inventory_hostname }}
```

Here, `inventory_hostname` is an Ansible built-in variable that automatically provides the inventory hostname of the target server.

Since the target server was `stapp01`, the generated file would contain:

```text
This file was created using Ansible on stapp01
```

This approach avoids hardcoding the server name in the template.

---

## Step 5: Update the Role Tasks

Next, I opened the main task file of the existing `httpd` role:

```bash
vi ~/ansible/roles/httpd/tasks/main.yml
```

I added the following task to copy the Jinja2 template to the Apache web directory:

```yaml
- name: Copy Jinja2 template to web server
  template:
    src: index.html.j2
    dest: /var/www/html/index.html
    owner: tony
    group: tony
    mode: '0777'
```

### Explanation

| Parameter | Purpose |
|-----------|---------|
| `template` | Uses the Ansible template module |
| `src` | Source Jinja2 template |
| `dest` | Destination HTML file |
| `owner` | Sets file owner to `tony` |
| `group` | Sets file group to `tony` |
| `mode` | Sets permissions to `0777` |

The template module processes the Jinja2 variable and creates the final HTML file on the remote server.

**Important:** I kept the existing `httpd` installation tasks in `main.yml` and added this task to the role instead of replacing the existing tasks.

---

## Step 6: Execute the Ansible Playbook

After updating the playbook, template, and role tasks, I returned to the Ansible working directory:

```bash
cd ~/ansible
```

I executed the playbook using:

```bash
ansible-playbook -i inventory playbook.yml
```

This command executes the Ansible playbook using the specified inventory file.

The playbook runs the `httpd` role on Application Server 1.

---

## Step 7: Verify the Generated HTML File

After successfully executing the playbook, I accessed Application Server 1:

```bash
ssh tony@stapp01
```

I checked the generated HTML file:

```bash
cat /var/www/html/index.html
```

Expected output:

```text
This file was created using Ansible on stapp01
```

This confirmed that the Jinja2 template was processed correctly.

---

## Step 8: Verify File Ownership and Permissions

Finally, I verified the file permissions and ownership:

```bash
ls -l /var/www/html/index.html
```

Expected permission and ownership information:

```text
-rwxrwxrwx ... tony tony ... /var/www/html/index.html
```

This confirmed:

- Owner: `tony`
- Group: `tony`
- Permissions: `0777`

---

# Understanding the Important Concepts

## 1. Ansible Roles

An Ansible role organizes automation tasks into reusable directories.

For this challenge, the role was:

```text
roles/
└── httpd/
    ├── tasks/
    │   └── main.yml
    └── templates/
        └── index.html.j2
```

## 2. Jinja2 Templates

Jinja2 templates allow dynamic content generation using variables.

Example:

```jinja2
This file was created using Ansible on {{ inventory_hostname }}
```

Ansible replaces the variable with the actual inventory hostname during execution.

## 3. inventory_hostname

`inventory_hostname` is a built-in Ansible variable.

It automatically identifies the hostname of the current inventory host.

For this challenge:

```text
inventory_hostname = stapp01
```

## 4. Ansible Template Module

The `template` module processes a Jinja2 template and transfers the generated file to the remote server.

Example:

```yaml
- name: Copy Jinja2 template
  template:
    src: index.html.j2
    dest: /var/www/html/index.html
```

## 5. File Permissions

The required permission was:

```text
0777
```

It means:

```text
Owner  → Read + Write + Execute
Group  → Read + Write + Execute
Others → Read + Write + Execute
```

---

# Important Validator Requirement

The KodeKloud validator removes the existing `httpd` installation and generated `index.html` file before running the playbook.

It then executes:

```bash
ansible-playbook -i inventory playbook.yml
```

Therefore, the playbook must be capable of performing the complete configuration from scratch.

The existing `httpd` role must install Apache, and the added template task must recreate the HTML file automatically.

Manually creating the HTML file is not sufficient.

---

# What I Learned

From this challenge, I learned and practiced:

- How Ansible roles organize automation tasks.
- How to configure an Ansible playbook.
- How to create Jinja2 templates.
- How to use `inventory_hostname` dynamically.
- How to use the Ansible `template` module.
- How to copy files to remote servers using Ansible.
- How to configure file ownership and permissions.
- How to execute playbooks using an inventory file.
- How to verify generated files on remote servers.
- Why automation should work from scratch without manual intervention.
- How Ansible simplifies server configuration and management.

# Challenge Status

Day 92 — Completed Successfully ✅

**Learned Ansible Roles, Jinja2 Templates, and dynamic inventory variables while automating Apache configuration.**

100 Days. 100 Challenges. One DevOps Journey. 🚀

I will continue documenting each challenge.
