# Hack The Box — Dancing (Starting Point | Tier 0)

> **Platform:** Hack The Box  
> **OS:** Windows  
> **Difficulty:** Very Easy  
> **Author:** Satish Sahani (`Mr-Sahani-207`)

---

## Overview

**Dancing** is an Active Starting Point machine on Hack The Box. In this box, I practiced basic network scanning and checked how file shares work on a Windows system. I found a custom shared folder that allowed login without a password and retrieved the target flag. *(All task answers, ports, share names, and flags are hidden to follow HTB rules for Active machines).*

---

## Step 1: Scanning the Target

First, I ran an Nmap scan on the target IP to see what ports and services were open:
```bash
nmap -sC -sV -oN initial_scan.txt <TARGET_IP>
```
* **Result:** Found an open file-sharing port (`[REDACTED]`).

---

## Step 2: Checking Shared Folders

Next, I used `smbclient` with `-N` (no password) to list all the shared folders available on the machine:
```bash
smbclient -N -L //<TARGET_IP>/
```
* **What I found:** Apart from the default system shares, there was one custom folder (`[REDACTED]`) created by the admin.

---

## Step 3: Getting the Flag

I connected to that custom folder without a password:
```bash
smbclient -N //<TARGET_IP>/<CUSTOM_SHARE>
```

Once inside, I checked the folders and downloaded the flag file to my Kali machine:
```text
smb: \> ls
smb: \> cd <FOLDER_NAME>
smb: \<FOLDER_NAME>\> ls
smb: \<FOLDER_NAME>\> get <FLAG_FILE>
smb: \<FOLDER_NAME>\> exit
```

---

## What I Learned

* Shared folders without password protection can leak sensitive files to anyone on the network.
* Admins should always disable guest/anonymous access and set proper user permissions on shared folders.
