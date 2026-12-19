# 🛡️ VAPT Report — Section 9: Outdated WordPress Plugin (Arbitrary File Download)

**Target Host:** `<TARGET_IP>:<PORT>`  
**Vulnerability:** Unauthenticated Path Traversal / Arbitrary File Download via Outdated Plugin  
**Severity:** High (CVSS: 7.5)  
**Status:** Open  

*(Note: Plugin names, versions, exploit IDs, target files, and flag values are redacted to follow HTB rules.)*

---

## 1. Executive Summary
During the security test on the target WordPress website (`http://<TARGET_IP>:<PORT>`), an **outdated third-party plugin (`<PLUGIN_NAME> <VERSION>`)** was found installed. A known public exploit exists for this version that allows anyone to read and download sensitive files from the server without logging in.

---

## 2. Technical Finding Details

* **Affected Service:** WordPress Web Application
* **Affected Component:** `<PLUGIN_NAME>` (`<VERSION>`)
* **Risk Level:** High
* **Root Cause:** The installed plugin version does not properly check file paths, allowing attackers to use path traversal (`../`) to read files outside the web folder.

---

## 3. Impact
Because this bug does not require a username or password, any attacker on the network can:
* Download sensitive files directly from the server (such as the target flag or system files).
* Steal website config files (like `wp-config.php`) containing database passwords.
* Use the leaked credentials or files to gain deeper access to the server.

---

## 4. Proof of Concept (PoC)
Scanning and fingerprinting the web application showed that it was running WordPress with an outdated plugin (`<PLUGIN_NAME> <VERSION>`). Checking public exploit databases revealed a matching unauthenticated **Arbitrary File Download / Path Traversal** exploit (`exploit.py`). Running this script against the target allowed moving up to the root directory and downloading the restricted target file (`HTB{REDACTED}`) without any login.

---

## 5. Remediation (How to Fix)
1. **Update Plugins & CMS:** Always keep WordPress core, themes, and all third-party plugins updated to the latest secure versions.
2. **Remove Unused Plugins:** Uninstall any plugin or theme that is no longer needed or no longer receives security updates.
3. **Validate File Paths:** Developers should strictly limit file-download inputs so users cannot use `../` to access folders outside the allowed web directory.
