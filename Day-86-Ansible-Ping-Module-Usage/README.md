# Day 86 - Ansible Ping Module Usage

## Challenge Overview

This is Day 86 of my **100 Days of DevOps Challenge by KodeKloud**.

The challenge was related to **Ansible Ad-Hoc Commands, SSH Authentication, and the Ansible Ping Module**.

The task required configuring passwordless SSH authentication from the Ansible Controller (Jump Host) using the `thor` user to Application Server 3 (`stapp03`) using the `banner` user.

After configuring SSH authentication, I updated the Ansible inventory file and used the Ansible ping module to verify connectivity with App Server 3.

### Challenge Requirement

Set up passwordless SSH authentication from the Ansible Controller to App Server 3 (`stapp03`) and verify the connection using the Ansible ping module.

The required inventory file was:

```text
/home/thor/ansible/inventory
```

The Ansible command needed to return:

```text
SUCCESS
"ping": "pong"
```

---

## Objectives

The objectives of this challenge are:

- Access the Ansible Controller using the `thor` user.
- Generate an SSH key pair on the Ansible Controller.
- Copy the public key to App Server 3.
- Configure passwordless SSH authentication for the `banner` user.
- Verify SSH connectivity without entering a password.
- Locate and update the Ansible inventory file.
- Add App Server 3 (`stapp03`) to the inventory.
- Configure `ansible_user=banner`.
- Execute the Ansible ping module.
- Verify successful communication using `SUCCESS` and `pong`.

---

## Environment

| Item | Details |
|------|---------|
| Challenge | 100 Days of DevOps |
| Platform | KodeKloud |
| Day | 86 |
| Ansible Controller | Jump Host |
| Controller User | `thor` |
| Target Server | App Server 3 |
| Target Hostname | `stapp03` |
| Remote User | `banner` |
| Authentication | Passwordless SSH |
| SSH Key Type | RSA |
| Inventory File | `/home/thor/ansible/inventory` |
| Ansible Module | `ping` |
| Expected Result | `SUCCESS` / `pong` |
| Status | Completed |

---

# Solution

## Step 1: Access the Ansible Controller

First, I accessed the Ansible Controller (Jump Host) using the `thor` user.

I verified the current user:

```bash
whoami
```

Expected output:

```text
thor
```

The Ansible Controller is the machine from which Ansible manages remote servers.

---

## Step 2: Generate an SSH Key Pair

Next, I generated an RSA SSH key pair for the `thor` user.

I used:

```bash
ssh-keygen
```

I accepted the default key location and continued through the prompts.

The generated SSH key files were:

```text
~/.ssh/id_rsa
~/.ssh/id_rsa.pub
```

The private key is:

```text
~/.ssh/id_rsa
```

The public key is:

```text
~/.ssh/id_rsa.pub
```

The private key remains on the Ansible Controller, while the public key is copied to the target server.

---

## Step 3: Copy the Public Key to App Server 3

After generating the SSH key pair, I copied the public key to App Server 3 using the `ssh-copy-id` command.

I used:

```bash
ssh-copy-id banner@stapp03
```

The server requested the password of the `banner` user.

I entered the password once to complete the initial public key installation.

The public key was added to the following file on App Server 3:

```text
/home/banner/.ssh/authorized_keys
```

This configured public-key authentication between the Ansible Controller and App Server 3.

---

## Step 4: Verify Passwordless SSH Authentication

After copying the public key, I tested the SSH connection:

```bash
ssh banner@stapp03
```

The connection was established without asking for the user's password.

This confirmed that passwordless SSH authentication was working successfully.

After verification, I returned to the Ansible Controller:

```bash
exit
```

---

## Step 5: Navigate to the Ansible Directory

Next, I navigated to the Ansible directory on the controller:

```bash
cd /home/thor/ansible
```

I checked the available files:

```bash
ls
```

The inventory file was located at:

```text
/home/thor/ansible/inventory
```

---

## Step 6: Update the Ansible Inventory

I opened the inventory file:

```bash
nano /home/thor/ansible/inventory
```

Initially, the inventory contained entries for `stapp01` and `stapp02`.

However, App Server 3 was missing.

I added the following entry:

```ini
stapp03 ansible_user=banner
```

The updated inventory included the existing servers and the new App Server 3 entry.

Example:

```ini
stapp01 ansible_user=<existing-user>
stapp02 ansible_user=<existing-user>
stapp03 ansible_user=banner
```

I saved the file and exited the editor.

**Why was this step necessary?**

Ansible uses the inventory file to identify the servers it can manage and the usernames it should use to connect to them.

Since the target server was missing from the inventory, I needed to add `stapp03` before running the Ansible command.

---

## Step 7: Execute the Ansible Ping Module

After configuring passwordless SSH and updating the inventory, I executed the Ansible ping module:

```bash
ansible stapp03 -i /home/thor/ansible/inventory -m ping
```

This command instructed Ansible to connect to App Server 3 using the inventory configuration and test communication.

The command components are:

- `ansible`: Runs Ansible.
- `stapp03`: Specifies the target server.
- `-i`: Specifies the inventory file.
- `/home/thor/ansible/inventory`: Inventory file location.
- `-m ping`: Executes the Ansible ping module.

---

## Step 8: Verify the Result

The command executed successfully and returned:

```text
stapp03 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

This confirmed that:

- Ansible successfully identified App Server 3.
- SSH authentication was successful.
- Ansible could execute its module on the target.
- Python was available and working on the target server.
- The Ansible ping module returned `pong`.

Therefore, the task was completed successfully.

---

# Understanding Important Concepts

## 1. Passwordless SSH Authentication

Passwordless SSH allows a user to connect to a remote server without entering the account password every time.

It works using two keys:

```text
Private Key → Remains on Ansible Controller
Public Key  → Stored on Remote Server
```

The public key is stored in:

```text
~/.ssh/authorized_keys
```

The private key should never be shared with remote servers.

## 2. Ansible Inventory

An inventory file contains information about the servers managed by Ansible.

For this challenge, the inventory file was:

```text
/home/thor/ansible/inventory
```

The important entry was:

```ini
stapp03 ansible_user=banner
```

Here:

- `stapp03` identifies the target server.
- `ansible_user=banner` tells Ansible to connect using the `banner` account.

## 3. Ansible Ping Module

The Ansible ping module checks whether Ansible can communicate with a managed server.

Unlike the normal Linux `ping` command, it does not simply test network connectivity.

It checks whether Ansible can connect through SSH, execute its module, and communicate with Python on the remote server.

Successful output:

```text
"ping": "pong"
```

---

# What I Learned

From this challenge, I learned and practiced:

- How Ansible uses a controller to manage remote servers.
- How to generate RSA SSH keys using `ssh-keygen`.
- How to configure passwordless SSH authentication.
- How to use `ssh-copy-id` to transfer public keys.
- The difference between private and public SSH keys.
- How to verify SSH authentication without a password.
- How Ansible inventory files work.
- How to add a remote server to an inventory.
- How to configure `ansible_user` for a target server.
- How to execute Ansible ad-hoc commands.
- How to use the Ansible ping module.
- The difference between the Linux network ping command and the Ansible ping module.
- How to verify successful Ansible connectivity using `SUCCESS` and `pong`.

# Challenge Status

Day 86 — Completed Successfully ✅

**Passwordless SSH configured, Ansible inventory updated, and App Server 3 successfully tested using the Ansible ping module.**

100 Days. 100 Challenges. One DevOps Journey. 🚀

I will continue documenting each challenge.
