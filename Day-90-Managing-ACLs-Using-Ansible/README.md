# Day 90 - Managing ACLs Using Ansible

## Challenge Overview

This is Day 90 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to **Ansible Automation and Linux Access Control Lists (ACLs)**. The task required creating specific files on three application servers in Stratos Datacenter while keeping the files owned by the `root` user and granting additional permissions to specific users or groups using ACLs.

To complete this challenge, I created an Ansible playbook named `playbook.yml` on the jump host. I used the existing inventory file to connect to all three application servers, create the required files, configure their ownership, and assign the requested ACL permissions.

### Challenge Requirement

Create the following files on the three application servers:

| Server | File | Owner | ACL Entity | Permission |
|---|---|---|---|---|
| App Server 1 | `blog.txt` | root | Group `tony` | Read |
| App Server 2 | `story.txt` | root | User `steve` | Read + Write |
| App Server 3 | `media.txt` | root | Group `banner` | Read + Write |

All files must be created inside:

```text
/opt/finance/
```

The playbook must be created at:

```text
/home/thor/ansible/playbook.yml
```

The task must be completed using Ansible with the existing inventory file.

---

## Objectives

The objectives of this challenge are:

- Access the jump host using the `thor` user.
- Navigate to `/home/thor/ansible`.
- Understand the existing Ansible inventory.
- Create an Ansible playbook named `playbook.yml`.
- Use Ansible to manage three application servers.
- Create empty files with root ownership.
- Assign ACL permissions to specific users and groups.
- Use the Ansible `copy` module to create files.
- Use the `ansible.posix.acl` module to manage ACL permissions.
- Execute the playbook using the provided inventory.
- Verify file ownership and ACL permissions.
- Understand how Ansible automates Linux permission management.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 90 |
| Working Server | Jump Host |
| User | `thor` |
| Working Directory | `/home/thor/ansible` |
| Inventory File | `inventory` |
| Playbook | `playbook.yml` |
| Application Servers | 3 |
| File Directory | `/opt/finance/` |
| Ansible Module | `ansible.builtin.copy` |
| ACL Module | `ansible.posix.acl` |
| Status | Completed |

---

# Solution

## Step 1: Access the Jump Host

First, I accessed the jump host using the `thor` user.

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

Next, I navigated to the Ansible working directory:

```bash
cd /home/thor/ansible
```

I checked the available files:

```bash
ls -l
```

The existing inventory file was already available in this directory.

---

## Step 3: Check the Ansible Inventory

Before creating the playbook, I checked the inventory file:

```bash
cat inventory
```

The inventory contains information about the remote servers that Ansible manages.

It is important to use the correct host aliases from the inventory when writing the playbook.

---

## Step 4: Create the Ansible Playbook

I created a new playbook named `playbook.yml`:

```bash
vi playbook.yml
```

The playbook contained three separate plays, one for each application server.

Each play performed two main tasks:

1. Create the required empty file with root ownership.
2. Assign the requested ACL permissions.

---

## Step 5: Configure Application Server 1

On Application Server 1, I created:

```text
/opt/finance/blog.txt
```

The file ownership was set to:

```text
Owner: root
Group: root
```

I used the Ansible `copy` module:

```yaml
- name: Create blog.txt with root ownership
  ansible.builtin.copy:
    content: ""
    dest: /opt/finance/blog.txt
    owner: root
    group: root
    mode: '0644'
```

Then I assigned read permission to the `tony` group:

```yaml
- name: Give read permission to tony group
  ansible.posix.acl:
    path: /opt/finance/blog.txt
    entity: tony
    etype: group
    permissions: r
    state: present
```

---

## Step 6: Configure Application Server 2

On Application Server 2, I created:

```text
/opt/finance/story.txt
```

The file ownership was kept as root.

```yaml
- name: Create story.txt with root ownership
  ansible.builtin.copy:
    content: ""
    dest: /opt/finance/story.txt
    owner: root
    group: root
    mode: '0644'
```

Next, I assigned read and write permissions to the `steve` user:

```yaml
- name: Give read and write permission to steve user
  ansible.posix.acl:
    path: /opt/finance/story.txt
    entity: steve
    etype: user
    permissions: rw
    state: present
```

---

## Step 7: Configure Application Server 3

On Application Server 3, I created:

```text
/opt/finance/media.txt
```

The file ownership was configured as root.

```yaml
- name: Create media.txt with root ownership
  ansible.builtin.copy:
    content: ""
    dest: /opt/finance/media.txt
    owner: root
    group: root
    mode: '0644'
```

Then I assigned read and write permissions to the `banner` group:

```yaml
- name: Give read and write permission to banner group
  ansible.posix.acl:
    path: /opt/finance/media.txt
    entity: banner
    etype: group
    permissions: rw
    state: present
```

---

## Step 8: Understand the Complete Playbook

The playbook used three plays to configure all three application servers.

The important Ansible configurations were:

### Become

```yaml
become: yes
```

This allows Ansible to execute tasks with elevated privileges.

### Copy Module

```yaml
ansible.builtin.copy:
```

Used to create the required empty files and configure their ownership.

### ACL Module

```yaml
ansible.posix.acl:
```

Used to assign additional permissions to specific users or groups.

### Entity Type

```yaml
etype: user
```

Used when assigning permissions to a specific user.

```yaml
etype: group
```

Used when assigning permissions to a specific group.

---

## Step 9: Validate the Playbook

Before executing the playbook, I checked its syntax:

```bash
ansible-playbook -i inventory playbook.yml --syntax-check
```

This checks the YAML syntax and playbook structure.

---

## Step 10: Execute the Playbook

I executed the playbook using the existing inventory:

```bash
ansible-playbook -i inventory playbook.yml
```

Ansible connected to the three application servers and performed the configured tasks.

The playbook was designed to run without requiring additional command-line arguments.

---

## Step 11: Verify Files and ACL Permissions

After executing the playbook, I verified that the files were created.

To check file ownership:

```bash
ls -l /opt/finance/
```

To inspect ACL permissions, I used:

```bash
getfacl /opt/finance/blog.txt
```

```bash
getfacl /opt/finance/story.txt
```

```bash
getfacl /opt/finance/media.txt
```

The expected ACL entries were:

### Application Server 1

```text
user::rw-
group::r--
group:tony:r--
mask::r--
other::r--
```

### Application Server 2

```text
user::rw-
user:steve:rw-
group::r--
mask::rw-
other::r--
```

### Application Server 3

```text
user::rw-
group::r--
group:banner:rw-
mask::rw-
other::r--
```

These are illustrative ACL entries; actual output can contain additional entries depending on the existing system permissions.

---

# Understanding ACL Permissions

Linux normally provides three basic permission categories:

- Owner
- Group
- Others

ACL allows additional permissions to be assigned to individual users and groups.

The main ACL permission symbols are:

| Symbol | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |
| `rw` | Read and Write |

The ACL module uses:

```yaml
entity:
etype:
permissions:
state:
```

These options specify who receives permissions, whether the entity is a user or group, and which permissions are assigned.

---

# What I Learned

From this challenge, I learned and practiced:

- How Ansible automates tasks across multiple Linux servers.
- How to work with Ansible inventory files.
- How to create multi-play Ansible playbooks.
- How to use `become: yes` for privilege escalation.
- How to create empty files using the Ansible copy module.
- How to configure file ownership using Ansible.
- What Linux Access Control Lists (ACLs) are.
- How to assign permissions to specific users and groups.
- How to use the `ansible.posix.acl` module.
- The difference between user ACLs and group ACLs.
- How to validate and execute an Ansible playbook.
- How to verify file ownership using `ls -l`.
- How to inspect detailed ACL permissions using `getfacl`.

# Challenge Status

Day 90 — Completed Successfully ✅

**Three application servers, three files, and different ACL permissions — all managed through a single Ansible playbook.**

100 Days. 100 Challenges. One DevOps Journey. 🚀

I will continue documenting each challenge.
