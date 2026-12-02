# Day 87 - Commands

This file contains the commands used during **Day 87 of my 100 Days of DevOps Challenge**.

The objective was to create an Ansible inventory and playbook to install the `sqlite` package on all three application servers using Ansible.

---

# Step 1: Access the Jump Host

Verify the current user:

```bash
whoami
```

Expected output:

```text
thor
```

---

# Step 2: Create the Playbook Directory

```bash
mkdir -p /home/thor/playbook
```

Navigate to the directory:

```bash
cd /home/thor/playbook
```

---

# Step 3: Create the Inventory File

```bash
vi inventory
```

Add the following configuration:

```ini
[app_servers]
stapp01 ansible_user=tony
stapp02 ansible_user=steve
stapp03 ansible_user=banner
```

Save and exit the file.

---

# Step 4: Verify the Inventory

```bash
cat inventory
```

---

# Step 5: Create the Ansible Playbook

```bash
vi playbook.yml
```

Add the following YAML:

```yaml
---
- name: Install SQLite on all application servers
  hosts: app_servers
  become: yes

  tasks:
    - name: Install SQLite package
      yum:
        name: sqlite
        state: present
```

Save and exit the file.

---

# Step 6: Verify the Playbook

Display the playbook:

```bash
cat playbook.yml
```

Check YAML syntax:

```bash
ansible-playbook --syntax-check -i inventory playbook.yml
```

Expected output:

```text
playbook: playbook.yml
```

---

# Step 7: Execute the Ansible Playbook

Run the playbook:

```bash
ansible-playbook -i inventory playbook.yml
```

This command executes the playbook on all servers listed in the inventory.

---

# Step 8: Verify Ansible Execution

Check the final play recap.

Expected result:

```text
PLAY RECAP
stapp01 : ok=... changed=... unreachable=0 failed=0
stapp02 : ok=... changed=... unreachable=0 failed=0
stapp03 : ok=... changed=... unreachable=0 failed=0
```

---

# Step 9: Verify SQLite Installation

Check SQLite on each server:

```bash
rpm -q sqlite
```

Alternatively, verify all servers from the Jump Host:

```bash
ansible app_servers -i inventory -m command -a "rpm -q sqlite"
```

---

# Quick Command Summary

```bash
# Verify current user
whoami

# Create playbook directory
mkdir -p /home/thor/playbook

# Navigate to playbook directory
cd /home/thor/playbook

# Create inventory
vi inventory

# Verify inventory
cat inventory

# Create Ansible playbook
vi playbook.yml

# Verify playbook
cat playbook.yml

# Check playbook syntax
ansible-playbook --syntax-check -i inventory playbook.yml

# Execute playbook
ansible-playbook -i inventory playbook.yml

# Verify SQLite installation
ansible app_servers -i inventory -m command -a "rpm -q sqlite"
```

---

# Important Ansible Commands

## Check Ansible Version

```bash
ansible --version
```

## Test Server Connectivity

```bash
ansible all -i inventory -m ping
```

## List Inventory Hosts

```bash
ansible-inventory -i inventory --list
```

## Check Playbook Syntax

```bash
ansible-playbook --syntax-check -i inventory playbook.yml
```

## Execute Playbook

```bash
ansible-playbook -i inventory playbook.yml
```

---

# Important Ansible Concepts

| Command / Parameter | Purpose |
|---------------------|---------|
| `ansible_user` | Specifies the remote SSH username |
| `hosts` | Specifies the target server group |
| `become: yes` | Enables privilege escalation |
| `yum` | Manages packages |
| `name: sqlite` | Specifies the package |
| `state: present` | Ensures the package is installed |
| `ansible-playbook` | Executes an Ansible playbook |
| `--syntax-check` | Checks playbook syntax |

---

# Important Lesson

Ansible allows us to manage multiple Linux servers from a single control node.

Instead of manually installing SQLite on three different servers, I used one inventory file and one playbook to automate the entire process.

The most important command for completing this challenge was:

```bash
ansible-playbook -i inventory playbook.yml
```

The main playbook configuration was:

```yaml
- name: Install SQLite
  hosts: app_servers
  become: yes

  tasks:
    - name: Install SQLite package
      yum:
        name: sqlite
        state: present
```

**Day 87 completed successfully.** 🚀
