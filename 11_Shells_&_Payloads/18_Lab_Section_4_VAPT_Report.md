# 🛡️ VAPT Report — Section 4: Unauthorized Bind Shell Listener (Remote Command Execution)

**Target Host:** `<TARGET_IP>`  
**Operating System:** Linux  
**Vulnerability:** Exposed Bind Shell Listener on TCP Port `7777`  
**Severity:** Critical (CVSS: 9.8)  
**Status:** Open  

*(Note: Specific IP addresses and flag values are redacted to follow HTB rules.)*

---

## 1. Executive Summary
During the security test on `<TARGET_IP>`, a **Bind Shell** was opened on **TCP port `7777`** using `netcat` (`nc`) and a named pipe (`/tmp/f`). Because the listener accepts connections without any password or encryption, any attacker on the network could connect directly, run system commands as the target user, and read restricted files (`/customscripts/flag.txt`).

---

## 2. Technical Finding Details

* **Affected Service:** Netcat Bind Shell (`/bin/bash` over TCP)
* **Affected Port:** `7777/tcp`
* **Risk Level:** Critical
* **Root Cause:** Outbound/inbound firewall rules allowed opening an unauthenticated listener on a high port (`7777/tcp`), and the system allowed running `nc` and `mkfifo` to bind an interactive shell directly to the network.

---

## 3. Impact
Because the bind shell has no authentication and runs over plain text, any attacker who can reach port `7777` can:
* Connect directly to the server and get a live Bash shell without a password.
* Read, copy, or delete sensitive files (such as `/customscripts/flag.txt`).
* Install backdoors or use the server to attack other machines inside the network.

---

## 4. Proof of Concept (PoC)
After gaining access to the target Linux machine via SSH (`htb-student`), a named pipe (`/tmp/f`) was created and connected to an interactive Bash shell listening on **TCP port `7777`** using `netcat`. Connecting to `<TARGET_IP>` on port `7777` from the testing machine immediately opened a remote command shell without asking for a password, allowing verification of the user account (`whoami`) and reading the target file (`/customscripts/flag.txt`).

---

## 5. Remediation (How to Fix)
1. **Block Unneeded Ports:** Configure host and network firewalls to block all unused inbound ports (like `7777/tcp`) and allow only required services (such as SSH on port `22`).
2. **Remove Risky Utilities & Pipes:** Restrict access to tools like `netcat` (`nc`) on production servers where they are not needed, and remove temporary named pipes (`/tmp/f`).
3. **Monitor Running Processes:** Regularly monitor active listening ports (`ss -tulpn`) and suspicious processes to catch unauthorized shells quickly.
