# Introduction to MSFconsole

## 1. Launching `msfconsole`
* Pre-installed on Kali Linux and Parrot Security OS.
* Start normally (with ASCII banner): `msfconsole`
* Start quietly (no banner): `msfconsole -q`
* Type `help` inside the console to see all available commands.

---

## 2. Keeping Metasploit Updated
* The old command `msfupdate` is mostly replaced by the OS package manager (`apt`).
* Run this in your Linux terminal (outside `msfconsole`):
  sudo apt update && sudo apt install metasploit-framework

---

## 3. Why Enumeration Comes First
* Before running any exploit, scan the target to find **running services** (HTTP, FTP, SQL, etc.) and their **exact versions**.
* **Service versions are the key**—outdated or unpatched software is usually the entry point into a target system.

---

## 4. MSF Engagement Structure (5 Stages)

| Stage | Purpose |
| :--- | :--- |
| **1. Enumeration** | Scan the target, validate services, and research vulnerabilities. |
| **2. Preparation** | Find the right exploit module and check/audit its code and options. |
| **3. Exploitation** | Run the module to gain initial access (a shell/foothold). |
| **4. Privilege Escalation** | Move from a low-level user to admin/root access. |
| **5. Post-Exploitation** | Pivot deeper into the network and collect/exfiltrate data. |

---

## Key Takeaway
Follow a structured workflow: **Enumerate first, prepare carefully, then exploit.**
