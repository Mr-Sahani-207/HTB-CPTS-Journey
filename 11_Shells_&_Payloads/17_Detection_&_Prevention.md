# Shells & Payloads — Section 17: Detection & Prevention

A quick summary of how defenders (Blue Team/SOC) detect active shells, payloads, and C2 traffic, along with practical mitigations to secure hosts and networks.

---

## 1. Key MITRE ATT&CK Tactics

| Tactic | Description |
| :--- | :--- |
| **Initial Access** | Gaining a foothold via public-facing web apps, misconfigured services (like SMB), or known vulnerabilities. |
| **Execution** | Running attacker-supplied code on a target (e.g., web shells, PowerShell one-liners, Metasploit payloads, or uploaded scripts). |
| **Command & Control (C2)** | Maintaining interactive access to issue commands and receive output over clear-text channels (Netcat) or disguised traffic (HTTP/S, DNS, Slack, Discord). |

---

## 2. Events to Watch For (Indicators of Compromise)

* **File Uploads:** Unusual files uploaded to web applications (common vector for web shells). Monitor application logs and scan uploads.
* **Suspicious Non-Admin Actions:** Standard users running commands like `whoami`, `bash`, `cmd`, or accessing SMB shares on other end-user workstations.
* **Anomalous Network Sessions:**
  * Traffic/heartbeats on non-standard ports (e.g., port `4444`, default for Meterpreter).
  * Sudden bulk `GET` / `POST` requests in short intervals.
  * Unexpected remote login attempts or unknown top talkers in NetFlow data.

---

## 3. Network Visibility & Traffic Inspection

* **Baseline & Topology:** Maintain updated network diagrams and understand normal traffic patterns so anomalies stand out quickly.
* **Layer 7 Visibility:** Modern firewalls and cloud controllers (e.g., Palo Alto, Cisco Meraki, Check Point) track applications, protocols, and inbound/outbound baselines.
* **Deep Packet Inspection (DPI):** Basic reverse/bind shells (like plain Netcat) send traffic in **clear text**. Tools like Wireshark can inspect the TCP stream and reveal exact commands executed (e.g., `net user` or `net localgroup`).

---

## 4. Protecting End Devices & Mitigations

End devices include workstations, servers, printers, NAS, cameras, and smart devices.

* **Antivirus & Firewall:** Keep Microsoft Defender (or AV) and firewalls enabled across all profiles (Domain, Private, Public) with regular patch management.
* **Application Sandboxing:** Isolate public-facing applications to limit the blast radius if exploited.
* **Least Privilege:** Restrict user permissions—standard users should not have admin or domain admin rights unless strictly required.
* **Host Segmentation & Hardening:** Place public-facing servers (web, VPN) in a **DMZ** to prevent lateral movement, and follow STIG hardening guides.
* **Strict Firewall & NAT Rules:** Allow only approved outbound/inbound ports and block unauthorized connections to break reverse and bind shells.

---

## Key Takeaway

No single control can stop every attack. Organizations need a **defense-in-depth** approach combining logging, network visibility, endpoint protection, and strict access controls.
