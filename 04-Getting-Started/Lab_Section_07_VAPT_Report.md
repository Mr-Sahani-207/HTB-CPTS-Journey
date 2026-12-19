# 🛡️ VAPT Report — Lab 1: Exposed Web Service on Non-Standard Port (8080)

**Target Host:** `<TARGET_IP>`  
**Vulnerability:** Web Service Exposed on Alternate Port (`8080/tcp`) & Version Disclosure  
**Severity:** Low / Informational  
**Status:** Open  

*(Note: The exact web server name and version are redacted to follow HTB rules.)*

---

## 1. Executive Summary
During the security test on `<TARGET_IP>`, an HTTP web service was found running on an alternate port (`8080/tcp`). Running a web server on a non-standard port does not hide it from scanners, and the service reveals its software details (`[REDACTED]`) to anyone on the network.

---

## 2. Technical Finding Details

* **Affected Service:** HTTP Web Server (`[REDACTED]`)
* **Affected Port:** `8080/tcp`
* **Risk Level:** Low / Informational
* **Root Cause:** The web server is exposed on port `8080` without firewall limits, and default headers share the software name and version.

---

## 3. Impact
Because the web service is reachable and shares its software version, an attacker can:
* Quickly find the alternate web port using a targeted scan.
* Identify the exact web server software to search for known bugs or default pages.
* Attack admin panels or outdated web apps hosted on that port.

---

## 4. Proof of Concept (PoC)
A targeted service version scan against port `8080/tcp` showed that the port was open and running an HTTP web service (`[REDACTED]`). This confirmed that a web application was reachable on a non-standard port and disclosed its server details without needing authentication.

---

## 5. Remediation (How to Fix)
1. **Restrict Port Access:** Use firewall rules so port `8080/tcp` is only reachable from trusted IP addresses or an internal proxy.
2. **Hide Server Banners:** Update web server settings to remove or mask exact software names and version numbers in HTTP responses.
3. **Keep Software Updated:** Regularly update the web server to patch known security issues.

---

# 🛡️ VAPT Report — Lab 2: Hidden Service on Non-Standard TCP Port

**Target Host:** `<TARGET_IP>`  
**Vulnerability:** Service Exposed on High / Non-Standard TCP Port  
**Severity:** Low / Informational  
**Status:** Open  

*(Note: The exact port number and service details are redacted to follow HTB rules.)*

---

## 1. Executive Summary
During the security test on `<TARGET_IP>`, a network service was discovered running on a high, non-standard TCP port (`[REDACTED]/tcp`). Because default scans only check the top 1,000 common ports, this service can be missed in quick checks, but a full scan easily finds it.

---

## 2. Technical Finding Details

* **Affected Service:** `[REDACTED]`
* **Affected Port:** `[REDACTED]/tcp`
* **Risk Level:** Low / Informational
* **Root Cause:** The service is moved to a high port instead of being properly blocked or restricted by a firewall.

---

## 3. Impact
Because the port is open across the network, an attacker can:
* Discover the hidden service quickly using a full 65,535-port scan (`-p-`).
* Fingerprint the running service version and look for weak settings or known exploits.
* Gain an extra entry point into the target system if the service is not well secured.

---

## 4. Proof of Concept (PoC)
A full TCP port scan covering all 65,535 ports identified an open non-standard port (`[REDACTED]/tcp`) hosting an active network service. This confirmed that relying on high ports does not prevent discovery during a proper security assessment.

---

## 5. Remediation (How to Fix)
1. **Use Proper Firewall Rules:** Do not rely on non-standard ports to hide services—block unneeded ports and allow access only from trusted IPs.
2. **Enforce Strong Authentication:** Require strong passwords or key-based login for all exposed services.
3. **Audit Open Ports Regularly:** Periodically run full-port scans to ensure no unwanted services are left open.

---

# 🛡️ VAPT Report — Lab 3: Sensitive Files Exposed on Authenticated SMB Share

**Target Host:** `<TARGET_IP>`  
**Vulnerability:** Sensitive Data Exposure Inside Restricted SMB Share  
**Severity:** Medium (CVSS: 6.5)  
**Status:** Open  

*(Note: Share credentials, directory names, and downloaded file contents are redacted to follow HTB rules.)*

---

## 1. Executive Summary
During the security test on `<TARGET_IP>`, the **SMB file-sharing service (port `445/tcp`)** was found open. While anonymous access to the restricted share was blocked, logging in with valid credentials allowed browsing internal user directories and downloading sensitive files (`[REDACTED]`).

---

## 2. Technical Finding Details

* **Affected Service:** SMB (File Sharing)
* **Affected Port:** `445/tcp`
* **Risk Level:** Medium
* **Root Cause:** Sensitive files are stored inside an SMB share directory where the provided user account has broad read permissions.

---

## 3. Impact
If a user account is compromised or has too much access, an attacker can:
* Log into the SMB share and list restricted internal directories.
* Download sensitive files, backups, or credentials stored in user folders.
* Use the leaked files to move deeper into the network or escalate privileges.

---

## 4. Proof of Concept (PoC)
A full TCP port scan confirmed that **SMB (port `445/tcp`)** was open. Listing the shares revealed a restricted disk share where anonymous login was denied. After authenticating with valid credentials (`<USERNAME>`), it was possible to browse internal user and restricted subdirectories and download sensitive files (`[REDACTED]`) directly from the share.

---

## 5. Remediation (How to Fix)
1. **Apply Least-Privilege Permissions:** Restrict SMB folder permissions so each user can only access the exact files they need for their job.
2. **Protect Sensitive Data:** Do not store plaintext passwords, secrets, or sensitive config files inside shared network folders.
3. **Restrict Network Access:** Use firewall rules to limit access to port `445/tcp` strictly to trusted internal devices.
