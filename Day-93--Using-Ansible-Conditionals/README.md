# Day 93 - Using Ansible Conditionals

## Challenge Overview

This is Day 93 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to **Ansible Conditionals**. The Nautilus DevOps team wanted to demonstrate how Ansible `when` conditions can be used to execute different tasks on different servers using a single playbook.

The task required creating an Ansible playbook on the jump host that copied different files from `/usr/src/dba` to `/opt/dba` on three application servers.

### Challenge Requirement

Create an Ansible playbook named `playbook.yml` inside:

```text
/home/thor/ansible/
```

The playbook must:

- Run against all servers using `hosts: all`.
- Copy `blog.txt` to App Server 1.
- Copy `story.txt` to App Server 2.
- Copy `media.txt` to App Server 3.
- Set the correct file owner on each server.
- Set file permissions to `0644`.
- Use `ansible_nodename` with `when` conditions.
- Execute successfully using the command `ansible-playbook -i inventory playbook.yml`.

---

## Objectives

The objectives of this challenge are:

- Understand Ansible conditionals.
- Understand how the `when` keyword works.
- Use Ansible facts such as `ansible_nodename`.
- Create a single playbook for multiple servers.
- Copy different files to different application servers.
- Set file ownership using the Ansible copy module.
- Set file permissions using `mode`.
- Use `become: yes` for privileged operations.
- Verify the playbook execution and copied files.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 93 |
| Control Node | Jump Host |
| Ansible User | `thor` |
| Inventory | `/home/thor/ansible/inventory` |
| Playbook | `/home/thor/ansible/playbook.yml` |
| Source Directory | `/usr/src/dba` |
| Destination Directory | `/opt/dba` |
| Module | `copy` |
| Conditional | `when` |
| Status | Completed |

---

# Solution

## Step 1: Access the Ansible Working Directory

First, I accessed the Ansible working directory on the jump host.

```bash
cd /home/thor/ansible
```

I checked the existing files:

```bash
ls -l
```

The inventory file was already available in this directory.

---

## Step 2: Verify the Inventory

I checked the inventory file to verify the application servers managed by Ansible.

```bash
cat inventory
```

The inventory contained the required application servers:

- App Server 1
- App Server 2
- App Server 3

---

## Step 3: Check the Source Files

The required files were already available on the jump host inside `/usr/src/dba`.

I checked the directory using:

```bash
ls -l /usr/src/dba
```

The required files were:

```text
blog.txt
story.txt
media.txt
```

---

## Step 4: Create the Ansible Playbook

Next, I created the required playbook:

```bash
nano playbook.yml
```

I added the following configuration:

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

I saved the file and exited the editor.

---

## Step 5: Understand the Ansible Conditional

The most important part of this challenge was the `when` condition.

For example:

```yaml
when: ansible_nodename == "stapp01"
```

This condition tells Ansible to execute the task only when the current server's hostname is `stapp01`.

Similarly:

```yaml
when: ansible_nodename == "stapp02"
```

executes the task only on App Server 2.

And:

```yaml
when: ansible_nodename == "stapp03"
```

executes the task only on App Server 3.

This allows one playbook to perform different operations on different servers.

---

## Step 6: Understand the File Ownership and Permissions

Each file required a specific owner and permission.

| Server | File | Owner | Permission |
|---------|------|-------|------------|
| App Server 1 | `blog.txt` | `tony` | `0644` |
| App Server 2 | `story.txt` | `steve` | `0644` |
| App Server 3 | `media.txt` | `banner` | `0644` |

The permission `0644` means:

- Owner: Read and Write
- Group: Read
- Others: Read

The copy module handles the file copying, ownership, and permissions.

---

## Step 7: Execute the Ansible Playbook

After creating the playbook, I executed it using:

```bash
ansible-playbook -i inventory playbook.yml
```

Ansible executed the playbook against all servers in the inventory.

The `when` conditions ensured that each server received only its required file.

---

## Step 8: Verify the Results

After successful execution, I verified that the files were copied to the correct servers.

### App Server 1

```bash
ssh tony@stapp01
ls -l /opt/dba/blog.txt
```

Expected permissions:

```text
-rw-r--r--
```

Owner:

```text
tony
```

### App Server 2

```bash
ssh steve@stapp02
ls -l /opt/dba/story.txt
```

Expected permissions:

```text
-rw-r--r--
```

Owner:

```text
steve
```

### App Server 3

```bash
ssh banner@stapp03
ls -l /opt/dba/media.txt
```

Expected permissions:

```text
-rw-r--r--
```

Owner:

```text
banner
```

---

## Troubleshooting

During this challenge, the most important thing was using the correct hostname in the `when` conditions.

Initially, incorrect hostname values can cause Ansible to skip the tasks because the conditions do not match the actual server names.

The correct hostname values were:

```text
App Server 1 = stapp01
App Server 2 = stapp02
App Server 3 = stapp03
```

For example, the correct condition for App Server 1 was:

```yaml
when: ansible_nodename == "stapp01"
```

After correcting the hostname conditions, the playbook executed successfully and copied the required files to their respective servers.

---

# What I Learned

From this challenge, I learned and practiced:

- How Ansible conditionals work.
- How to use the `when` keyword.
- How to use `ansible_nodename` to identify managed servers.
- How to execute different tasks on different servers using one playbook.
- How to use the Ansible `copy` module.
- How to copy files from a control node to managed nodes.
- How to set file ownership using `owner` and `group`.
- How to set file permissions using `mode: '0644'`.
- How `become: yes` provides privilege escalation.
- How Ansible facts help automate server management.
- Why correct hostname values are important when using conditional statements.

# Challenge Status

Day 93 — Completed Successfully ✅

**One Playbook. Three Servers. Three Different Files. Ansible Conditionals in Action!**

100 Days. 100 Challenges. One DevOps Journey. 🚀

I will continue documenting each challenge.
