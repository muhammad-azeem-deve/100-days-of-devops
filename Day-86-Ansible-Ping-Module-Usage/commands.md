# Day 86 - Commands

This file contains the commands used during **Day 86 of my 100 Days of DevOps Challenge by KodeKloud**.

The objective was to configure passwordless SSH from the Ansible Controller (`thor`) to App Server 3 (`stapp03`) using the `banner` user and verify connectivity using the Ansible ping module.

---

# Step 1: Verify the Current User

```bash
whoami
```

Expected output:

```text
thor
```

---

# Step 2: Generate SSH Key Pair

Generate an RSA SSH key pair:

```bash
ssh-keygen
```

Press Enter to accept the default location.

The generated files:

```text
~/.ssh/id_rsa
~/.ssh/id_rsa.pub
```

---

# Step 3: Verify Generated SSH Keys

List the SSH directory:

```bash
ls -la ~/.ssh/
```

Display the public key:

```bash
cat ~/.ssh/id_rsa.pub
```

---

# Step 4: Copy Public Key to App Server 3

Copy the public key to the `banner` user on App Server 3:

```bash
ssh-copy-id banner@stapp03
```

Enter the `banner` user's password when prompted for the initial setup.

---

# Step 5: Test Passwordless SSH

Connect to App Server 3:

```bash
ssh banner@stapp03
```

The connection should work without asking for the account password.

Exit the remote server:

```bash
exit
```

---

# Step 6: Navigate to the Ansible Directory

```bash
cd /home/thor/ansible
```

List the directory contents:

```bash
ls
```

---

# Step 7: Open the Inventory File

```bash
nano /home/thor/ansible/inventory
```

Add the following entry:

```ini
stapp03 ansible_user=banner
```

Do not remove the existing server entries.

Example inventory:

```ini
stapp01 ansible_user=<existing-user>
stapp02 ansible_user=<existing-user>
stapp03 ansible_user=banner
```

Save and exit the file.

---

# Step 8: Verify Inventory Configuration

Display the inventory file:

```bash
cat /home/thor/ansible/inventory
```

Make sure that the following entry exists:

```ini
stapp03 ansible_user=banner
```

---

# Step 9: Execute Ansible Ping Module

Run the Ansible ping command:

```bash
ansible stapp03 -i /home/thor/ansible/inventory -m ping
```

---

# Step 10: Verify Successful Output

Expected output:

```text
stapp03 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

The `SUCCESS` status and `pong` response confirm successful Ansible communication.

---

# Understanding the Main Commands

## ssh-keygen

```bash
ssh-keygen
```

Generates a public and private SSH key pair.

## ssh-copy-id

```bash
ssh-copy-id banner@stapp03
```

Copies the public SSH key to the remote user's `authorized_keys` file.

## ssh

```bash
ssh banner@stapp03
```

Connects to App Server 3 using SSH.

## nano

```bash
nano /home/thor/ansible/inventory
```

Opens the Ansible inventory file for editing.

## ansible ping

```bash
ansible stapp03 -i /home/thor/ansible/inventory -m ping
```

Tests Ansible connectivity with the specified target server.

---

# Quick Command Summary

```bash
# Verify current user
whoami

# Generate RSA SSH key pair
ssh-keygen

# Check generated SSH keys
ls -la ~/.ssh/

# Copy public key to App Server 3
ssh-copy-id banner@stapp03

# Test passwordless SSH
ssh banner@stapp03

# Exit remote server
exit

# Navigate to Ansible directory
cd /home/thor/ansible

# Open inventory file
nano /home/thor/ansible/inventory

# Add target server
stapp03 ansible_user=banner

# Verify inventory
cat /home/thor/ansible/inventory

# Execute Ansible ping module
ansible stapp03 -i /home/thor/ansible/inventory -m ping
```

---

# Important Lesson

Ansible requires proper SSH authentication and a correctly configured inventory to manage remote servers.

For this challenge, the two most important commands were:

```bash
ssh-copy-id banner@stapp03
```

and:

```bash
ansible stapp03 -i /home/thor/ansible/inventory -m ping
```

The first command configured passwordless SSH authentication, while the second verified Ansible connectivity.

**Day 86 completed successfully.** 🚀
