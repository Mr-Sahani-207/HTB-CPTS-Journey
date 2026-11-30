# File Transfers — Introduction & Methodology Notes

## Why File Transfers Matter in Pentesting

* **Post-Exploitation & Enumeration:** After getting initial access (like a reverse shell) on a target machine, we often need to upload enumeration scripts (e.g., `LinPEAS`, `PowerUp.ps1`) or privilege escalation binaries (e.g., `PrintSpoofer`) from our attack box.

* **Data Exfiltration:** We also need reliable ways to download sensitive files, configuration data, or password hashes from the target machine back to our local machine.

---

## Common Security Controls That Block Transfers

* **Host-Based Controls:**

  * **Application Whitelisting / Control Policies:** Can block specific tools like PowerShell or unauthorized executables.

  * **Antivirus (AV) & EDR:** Can detect, flag, or delete known offensive binaries and scripts during transfer.

* **Network-Based Controls:**

  * **Firewalls:** Often block outbound traffic on specific ports (e.g., blocking FTP on TCP port `21` while allowing SMB on TCP port `445` or HTTP/HTTPS on `80`/`443`).

  * **Web Content Filtering:** Blocks access to public file-sharing websites such as GitHub, Google Drive, or Dropbox.

  * **IDS / IPS:** Monitors network traffic for unusual file transfers or suspicious protocols.

---

## Key Pentester Takeaway

* Never rely on a single file transfer method. If one tool or port is blocked (for example, PowerShell is restricted or port `21` is filtered), pivot to alternative protocols and built-in OS utilities (such as SMB via `impacket-smbserver`, HTTP, Base64 encoding, or native living-off-the-land binaries).
