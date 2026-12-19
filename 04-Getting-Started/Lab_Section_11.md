# 🛡️ VAPT Report — Multi-Stage Privilege Escalation (`<USER_1>` → `<USER_2>` → `root`)

**Target Host:** `<TARGET_IP>`  
**Operating System:** Linux  
**Vulnerability:** Overly Permissive `sudo` Rule & Readable Root SSH Private Key  
**Severity:** Critical (CVSS: 9.8)  
**Status:** Open  

*(Note: Usernames, file paths, SSH port, and flag values are redacted to follow HTB rules.)*

---

## 1. Executive Summary
During the security test on `<TARGET_IP>`, two separate Linux permission issues were found and chained together. First, a low-privileged user (`<USER_1>`) was allowed to open a shell as another user (`<USER_2>`) without a password. Second, `<USER_2>` could read the administrator's private SSH key. Together, these issues allowed a normal user to gain full **`root` (admin)** control over the server.

---

## 2. Technical Finding Details

* **Affected Users:** `<USER_1>`, `<USER_2>`, and `root`
* **Affected Service / File:** `sudoers` configuration & `<EXPOSED_SSH_KEY_PATH>`
* **Risk Level:** Critical
* **Root Cause:** A `NOPASSWD` rule allowed switching to `<USER_2>` without authentication, and weak file permissions allowed `<USER_2>` to read a privileged user's private SSH key.

---

## 3. Impact
Because these two issues can be chained together, an attacker with basic `<USER_1>` access can:
* Switch to `<USER_2>` without a password and read their restricted files.
* Steal the `root` user's private SSH key from the server.
* Log in directly as `root` over SSH and gain complete control of the system.
* Read, change, or delete any file and compromise the entire server.

---

## 4. Proof of Concept (PoC)
While logged in as `<USER_1>`, checking `sudo` permissions revealed a `NOPASSWD` rule that allowed running a shell (`/bin/bash`) as `<USER_2>` without a password. After switching to `<USER_2>` and checking the system for weak permissions, a readable private SSH key belonging to `root` was found at `<EXPOSED_SSH_KEY_PATH>`. Copying this key to the testing machine, setting `600` permissions, and using it to connect over SSH immediately granted full `root` access and confirmed access to the restricted flag (`<REDACTED>`).

---

## 5. Remediation (How to Fix)
1. **Restrict `sudo` Rules:** Remove the `NOPASSWD` shell rule for `<USER_1>`. Only allow users to run specific, safe commands instead of full shells like `/bin/bash`.
2. **Fix SSH Key Permissions:** Restrict the root SSH directory and private key so only `root` can access them (`chmod 700 /root/.ssh` and `chmod 600 /root/.ssh/id_rsa`).
3. **Disable Direct Root SSH Login:** Update `/etc/ssh/sshd_config` to set `PermitRootLogin no` and restart the SSH service.
