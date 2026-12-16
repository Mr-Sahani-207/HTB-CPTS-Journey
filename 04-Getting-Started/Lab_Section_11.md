### Privilege Escalation Methodology — Multi-Stage Escalation (`<USER_1>` → `<USER_2>` → `root`)

#### Step 1: Lateral Movement (`<USER_1>` → `<USER_2>`)

* **Enumeration:** Checked `sudo` privileges while logged in as `<USER_1>`:
  ```bash
  sudo -l
  ```
* **Vulnerability Identified:** The output showed a `NOPASSWD` rule allowing `<USER_1>` to run a shell binary as `<USER_2>` without entering a password.
* **Execution:** Switched user context to `<USER_2>`:
  ```bash
  sudo -u <USER_2> /bin/bash
  ```
* **Milestone:** Gained shell access as `<USER_2>` and verified access to the user's restricted files (`<REDACTED>`).

---

#### Step 2: Post-Lateral Enumeration (`<USER_2>` Context)

* **Sudo Check:** Running `sudo -l` as `<USER_2>` required a password, ruling out direct `sudo` privilege abuse.
* **SUID Enumeration:** Scanned the filesystem for SUID binaries:
  ```bash
  find / -perm -4000 -type f 2>/dev/null
  ```
  * **Finding:** Only standard system binaries appeared, with no exploitable custom SUID executables.
* **Weak File Permissions:** Further filesystem enumeration revealed misconfigured permissions on a sensitive SSH directory, allowing `<USER_2>` to read a privileged user's private SSH key.

---

#### Step 3: Vertical Privilege Escalation (`<USER_2>` → `root`)

* **Private Key Extraction:** Read the contents of the exposed private SSH key:
  ```bash
  cat <EXPOSED_SSH_KEY_PATH>
  ```
* **Key Staging on Attack Box:** Saved the extracted private key locally:
  ```bash
  nano /tmp/id_rsa_target
  ```
* **Permission Hardening:** Restricted file permissions to owner-only (`600`), as required by the SSH client:
  ```bash
  chmod 600 /tmp/id_rsa_target
  ```
* **Privileged Login via SSH Identity File:** Logged in directly as `root` using the `-i` identity flag:
  ```bash
  ssh -i /tmp/id_rsa_target root@<TARGET_IP> -p <PORT>
  ```
* **Milestone:** Achieved full `root` access and verified privileged flag retrieval (`<REDACTED>`).

* **Takeaway:** Privilege escalation often requires chaining multiple small misconfigurations—check `sudo -l` for lateral user movement first, then re-run enumeration (SUID, cron jobs, readable SSH keys, and file permissions) under each newly compromised user context.
