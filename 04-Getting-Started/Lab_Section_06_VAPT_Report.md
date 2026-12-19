# 🛡️ VAPT Report — Non-Standard Port Service Exposure (SSH Banner Disclosure)

**Target Host:** `<TARGET_IP>`  
**Operating System:** Linux (Ubuntu)  
**Vulnerability:** Exposed SSH Service on Non-Standard Port & Banner Disclosure  
**Severity:** Low / Informational  
**Status:** Open  

*(Note: The raw SSH banner value is redacted to follow HTB rules for exercise answers.)*

---

## 1. Executive Summary
During the security test on `<TARGET_IP>`, an **SSH service (`OpenSSH 8.2p1`)** was found running on a high, non-standard port (`41374/tcp`). Moving a service to a different port does not stop attackers from finding it, and the server also shares its exact software version in its banner.

---

## 2. Technical Finding Details

* **Affected Service:** SSH (`OpenSSH 8.2p1`)
* **Affected Port:** `41374/tcp`
* **Risk Level:** Low / Informational
* **Root Cause:** The service is hidden on a non-standard port instead of being blocked by a firewall, and default banner settings reveal the exact SSH and Ubuntu version.

---

## 3. Impact
Because the service is reachable and reveals its version banner, an attacker on the network can:
* Find the hidden SSH port quickly using a full-port scan.
* Identify the exact software version (`OpenSSH 8.2p1`) and OS (`Ubuntu Linux`) to search for known bugs or exploits.
* Attempt password guessing or brute-force attacks if strong controls are not in place.

---

## 4. Proof of Concept (PoC)
A targeted service scan against port `41374/tcp` showed that the port was open and running **OpenSSH 8.2p1** on **Ubuntu Linux**. Connecting to the port directly also returned the raw SSH banner without requiring any authentication, confirming both the hidden service and its version disclosure.

---

## 5. Remediation (How to Fix)
1. **Do Not Rely on Hidden Ports Alone:** Moving SSH to a high port is not a real security fix—always protect it with proper firewall rules.
2. **Restrict Access:** Allow SSH connections only from trusted IP addresses or a VPN.
3. **Use Strong Authentication:** Disable password login and require SSH key-based login instead.
4. **Keep Software Updated:** Regularly update OpenSSH and Ubuntu to patch known security issues.
