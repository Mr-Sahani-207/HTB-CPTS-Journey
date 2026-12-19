# 🛡️ VAPT Report — Redeemer (Unauthenticated Service Access)

**Target Host:** `<TARGET_IP>` (Redeemer)  
**Operating System:** Linux  
**Vulnerability:** Unauthenticated Access to Exposed Network Service  
**Severity:** High (CVSS: 7.5)  
**Status:** Open  

*(Note: Specific service names, versions, ports, commands, and flag values are redacted to follow HTB rules for Active machines.)*

---

## 1. Executive Summary
During the security test on the target Linux machine (`Redeemer`), an internal network service (`<REDACTED_SERVICE>`) was found open and reachable without any password or authentication. Anyone on the network could connect directly, view server details, and read sensitive stored data.

---

## 2. Technical Finding Details

* **Affected Service:** `<REDACTED_SERVICE>` (`<REDACTED_VERSION>`)
* **Affected Port:** `<PORT>/tcp`
* **Risk Level:** High
* **Root Cause:** The service is exposed to the network without authentication enabled, allowing unauthenticated users to connect and run data-reading commands.

---

## 3. Impact
Because the service does not require login credentials, any attacker on the network can:
* Connect remotely and inspect server details and software versions.
* Browse internal databases or storage indexes without authorization.
* Read, steal, or modify sensitive data stored in the service.

---

## 4. Proof of Concept (PoC)
A full port scan of the target machine revealed an open TCP port running `<REDACTED_SERVICE>`. Connecting remotely with the standard command-line client immediately opened an interactive session without asking for a username or password. From there, it was possible to view the active storage index, list all stored keys, and read the restricted target value directly.

---

## 5. Remediation (How to Fix)
1. **Enable Authentication:** Set a strong password or authentication rule in the service configuration so unauthenticated connections are rejected.
2. **Restrict Network Access:** Bind the service strictly to `localhost` (`127.0.0.1`) if remote access is not needed, and block `<PORT>/tcp` using a firewall.
3. **Disable Dangerous Commands:** Restrict or rename high-risk administrative commands in production to prevent unauthorized data inspection or changes.
