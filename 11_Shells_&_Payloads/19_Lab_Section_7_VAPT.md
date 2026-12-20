# 🛡️ VAPT Report — Remote Code Execution via SMB PsExec (`ADMIN$` Abuse)  **Target Host:** `<TARGET_IP>` **Operating System:** Windows **Vulnerability:** Exposed SMB Admin Share (`ADMIN$`) Allowing Remote Service Execution (`psexec`)  
**Severity:** Critical (CVSS: 9.8)  
**Status:** Open  

*(Note: Credentials, IP addresses, and file contents are redacted for security.)*

---

## 1. Executive Summary
During the security test on `<TARGET_IP>`, the **Windows SMB service (Port `445/tcp`)** was found open with writable administrative shares (`ADMIN$`). Using valid administrative credentials, an attacker can authenticate remotely, upload a payload to `ADMIN$`, and run it as a Windows service. This grants the highest system privileges (`NT AUTHORITY\SYSTEM`) and complete control over the machine.

---

## 2. Technical Finding Details

* **Affected Service:** SMB / Administrative Share (`ADMIN$`)
* **Affected Port:** `445/tcp`
* **Module Used:** `exploit/windows/smb/psexec` (Metasploit)
* **Risk Level:** Critical
* **Root Cause:** Administrative SMB shares (`ADMIN$`, `C$`) are reachable over the network, and the provided account has permission to write files and create system services remotely.

---

## 3. Impact
Because remote service execution works over SMB with administrative credentials, an attacker can:
* Gain full **`NT AUTHORITY\SYSTEM`** (highest admin) access on the target Windows machine.
* Read, copy, or delete any normal or hidden files inside user folders (`C:\Users\<USERNAME>`).
* Install backdoors, steal passwords, or use the compromised machine to move laterally to other systems on the network.

---

## 4. Proof of Concept (PoC)
Using Metasploit's `exploit/windows/smb/psexec` module with valid credentials (`<USERNAME>`), a connection was made to the target over **SMB (Port `445`)**. The module automatically uploaded a payload to the `ADMIN$` share and executed it as a Windows service, immediately returning a Meterpreter session running as `NT AUTHORITY\SYSTEM`. Dropping into the Windows shell confirmed full system privileges (`whoami`) and allowed listing both normal and hidden files inside `C:\Users\<USERNAME>`.

---

## 5. Remediation (How to Fix)
1. **Restrict SMB Port `445`:** Use firewall rules so port `445/tcp` is only reachable from trusted internal systems and never exposed broadly.
2. **Disable Unneeded Admin Shares:** Restrict or disable remote access to administrative shares (`ADMIN$`, `C$`) where they are not strictly required.
3. **Follow Least Privilege:** Do not use local or domain administrator accounts for daily tasks; limit which accounts can remotely log in and create services.
4. **Use Strong Passwords & Monitoring:** Enforce strong, unique passwords and monitor Windows Event Logs for suspicious remote service creation (often flagged by AV/EDR).
