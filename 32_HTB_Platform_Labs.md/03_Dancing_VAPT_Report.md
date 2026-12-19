# 🛡️ VAPT Report — Dancing (Unauthenticated SMB Share Access)

**Target Host:** `<TARGET_IP>` (Dancing)  
**Operating System:** Windows  
**Vulnerability:** Anonymous / Guest Access Enabled on Custom SMB Share  
**Severity:** High (CVSS: 7.5)  
**Status:** Open  

*(Note: Specific port numbers, share names, and flag values are redacted to follow HTB rules for Active machines.)*

---

## 1. Executive Summary
During the security test on the target Windows machine (`Dancing`), a custom network file share was found open without requiring a password. Because anonymous/guest access was enabled, anyone on the network could connect to the share, browse folders, and download sensitive files.

---

## 2. Technical Finding Details

* **Affected Service:** SMB (Windows File Sharing)
* **Affected Port:** `[REDACTED]`
* **Risk Level:** High
* **Root Cause:** Guest/anonymous authentication is allowed on a custom admin-created shared folder, bypassing username and password checks.

---

## 3. Impact
Because the shared folder does not require login credentials, any attacker on the network can:
* Browse internal folders and view sensitive company or user files.
* Download confidential data, backups, or credentials stored in the share.
* Use leaked information from the files to attack other accounts or systems on the network.

---

## 4. Proof of Concept (PoC)
A scan of the target machine revealed an open Windows file-sharing port. By listing the available network shares without a password, a custom shared folder was discovered alongside the default system shares. Connecting directly to this folder using anonymous access allowed browsing its subdirectories and downloading the restricted flag file to the local machine without any authentication.

---

## 5. Remediation (How to Fix)
1. **Disable Anonymous/Guest Access:** Turn off guest and null-session logins on all SMB shares so users must enter valid credentials.
2. **Set Proper Permissions:** Restrict folder access strictly to authorized users and apply the principle of least privilege (read-only where possible).
3. **Restrict Network Exposure:** Use firewall rules to block external access to SMB ports and allow connections only from trusted internal IP addresses.
