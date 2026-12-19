# 🛡️ VAPT Report — Fawn (Anonymous FTP Misconfiguration)

**Target Host:** `10.129.127.22` (Fawn)  
**Operating System:** Linux (Ubuntu)  
**Vulnerability:** Anonymous FTP Login Enabled  
**Severity:** Medium / High (CVSS: 7.5)  
**Status:** Open  

---

## 1. Executive Summary
During the security test on `10.129.127.22`, a file transfer service called **FTP (`vsftpd 3.0.3` on TCP port 21)** was found open. The server allowed **anonymous login**, meaning anyone could connect without a valid username or password and download sensitive files (`flag.txt`).

---

## 2. Technical Finding Details

* **Affected Service:** FTP (`vsftpd 3.0.3`)
* **Affected Port:** `21/tcp`
* **Risk Level:** Medium / High
* **Root Cause:** Anonymous login is enabled in the FTP configuration, allowing unauthenticated users to browse and download files.

---

## 3. Impact
Because anonymous access is allowed over plaintext FTP, any attacker on the network can:
* Access and download sensitive or internal files without needing credentials.
* Discover backup files, config data, or passwords stored on the FTP share.
* Capture usernames, passwords, and file contents in plain text if someone logs in normally, because FTP does not encrypt traffic.

---

## 4. Proof of Concept (PoC)
A scan of the target machine showed that **FTP (`vsftpd 3.0.3` on port 21)** was open. Connecting to the server using the `anonymous` username with a blank password immediately granted access (`230 Login successful`). Once inside, it was possible to list the directory contents and download the restricted `flag.txt` file without any authentication.

---

## 5. Remediation (How to Fix)
1. **Disable Anonymous FTP Login:** Open `/etc/vsftpd.conf`, set `anonymous_enable=NO`, and restart the `vsftpd` service.
2. **Use SFTP Instead of FTP:** Replace unencrypted FTP (port 21) with encrypted **SFTP over SSH (port 22)** to protect logins and files in transit.
3. **Restrict Access:** Use firewall rules to allow file transfer connections only from trusted IP addresses.
