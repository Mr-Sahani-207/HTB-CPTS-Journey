# 🛰️ Nmap (Network Mapper & Vulnerability Scanner)

`Nmap` is the standard network discovery and security auditing tool. It finds open ports, identifies running services and versions, detects operating systems, and checks for known vulnerabilities using the **Nmap Scripting Engine (NSE)**.

* **Script Language:** All NSE scripts are written in `Lua`.
* **Default Port Range:** By default, Nmap scans only the top **1,000 TCP ports**.
* **Firewall & IDS Logs:** Scanning a target with Nmap can log your IP address in the victim's Firewall or IDS.

---

## ⭐ The Golden Steps (Most Used in HTB Labs & Pentesting)

Whenever you get a new target IP in an HTB lab or pentest, run these **3 steps**:

1. **Step 1 — Fast Full Port Scan (Find all open TCP ports):**
   ```bash
   sudo nmap -p- --min-rate=1000 --open -Pn <TARGET_IP>
   ```

2. **Step 2 — Deep Service, Version & Default Script Scan on Found Ports:**
   ```bash
   sudo nmap -sC -sV -p <PORT_1>,<PORT_2> -oA nmap_scan <TARGET_IP>
   ```

3. **Step 3 — Vulnerability Scan (Open ports, versions & known vulnerabilities):**
   ```bash
   nmap -sV --script vuln <TARGET_IP>
   ```

---

## 🛠️ Top Nmap Commands & Flags (Complete List)

1. **Vulnerability Script Scan (`--script vuln`)**
   * **When to use:** Use this to find open ports, service versions, and known vulnerabilities/CVEs (like `MS17-010`). *(Tip: Run with `-p <PORT_1>,<PORT_2>` for faster results on specific open ports.)*
   * **Command:**
     ```bash
     nmap -sV --script vuln <TARGET_IP>
     ```

2. **Service Version Detection (`-sV`)**
   * **When to use:** Use this to find the software name and version running on open ports.
   * **Command:**
     ```bash
     nmap -sV <TARGET_IP>
     ```

3. **TCP SYN Stealth Scan (`-sS`)**
   * **When to use:** Use this for a fast half-open scan that avoids creating a full TCP connection.
   * **Command:**
     ```bash
     sudo nmap -sS <TARGET_IP>
     ```

4. **TCP Connect Scan (`-sT`)**
   * **When to use:** Use this when you do not have root access (completes a full 3-way TCP handshake).
   * **Command:**
     ```bash
     nmap -sT <TARGET_IP>
     ```

5. **UDP Port Scan (`-sU`)**
   * **When to use:** Use this to scan only UDP ports (like DNS `53` and SNMP `161`).
   * **Command:**
     ```bash
     sudo nmap -sU <TARGET_IP>
     ```

6. **Default NSE Scripts (`-sC`)**
   * **When to use:** Use this to run default built-in Nmap scripts for extra enumeration.
   * **Command:**
     ```bash
     nmap -sC <TARGET_IP>
     ```

7. **OS Detection (`-O`)**
   * **When to use:** Use this to check which Operating System (Linux or Windows) is running on the target.
   * **Command:**
     ```bash
     sudo nmap -O <TARGET_IP>
     ```

8. **Host Discovery / Ping Sweep (`-sn`)**
   * **When to use:** Use this to check which hosts are live/online on a network without scanning ports.
   * **Command:**
     ```bash
     nmap -sn <TARGET_IP/24>
     ```

9. **Timing Templates (`-T0` to `-T5`)**
   * **When to use:** Use this to control scan speed depending on stealth needs (`-T0` Paranoid, `-T1` Sneaky, `-T2` Polite, `-T3` Normal/default, `-T4` Aggressive/fast for CTFs, `-T5` Insane/maximum speed).
   * **Command:**
     ```bash
     nmap -T4 <TARGET_IP>
     ```

10. **Aggressive Scan (`-A`)**
    * **When to use:** Use this to run OS detection (`-O`), version scan (`-sV`), default scripts (`-sC`), and traceroute in one scan (very noisy).
    * **Command:**
      ```bash
      sudo nmap -A <TARGET_IP>
      ```

11. **Xmas Scan (`-sX`)**
    * **When to use:** Use this to send FIN, PSH, and URG flags to bypass basic firewalls *(works on Linux/macOS, fails on Windows)*.
    * **Command:**
      ```bash
      sudo nmap -sX <TARGET_IP>
      ```

12. **Null Scan (`-sN`)**
    * **When to use:** Use this to send packets with no flags set to bypass basic firewalls.
    * **Command:**
      ```bash
      sudo nmap -sN <TARGET_IP>
      ```

13. **FIN Scan (`-sF`)**
    * **When to use:** Use this to send only the FIN flag to bypass basic firewalls.
    * **Command:**
      ```bash
      sudo nmap -sF <TARGET_IP>
      ```

14. **Fast Scan (`-F`)**
    * **When to use:** Use this to scan only the top 100 most common ports for a quick check.
    * **Command:**
      ```bash
      nmap -F <TARGET_IP>
      ```

15. **All 65,535 Ports Scan (`-p-`)**
    * **When to use:** Use this to scan all 65,535 TCP ports on the target.
    * **Command:**
      ```bash
      nmap -p- <TARGET_IP>
      ```

16. **Scan a Range of Ports (`-p <start>-<end>`)**
    * **When to use:** Use this to scan only the ports within a specific range.
    * **Command:**
      ```bash
      nmap -p 1-1000 <TARGET_IP>
      ```

17. **Scan Specific Ports (`-p`)**
    * **When to use:** Use this to scan only the exact port numbers you enter.
    * **Command:**
      ```bash
      nmap -p 22,25,80 <TARGET_IP>
      ```

18. **Decoy Scan (`-D`)**
    * **When to use:** Use this to hide your real IP by sending random fake (decoy) IPs alongside yours.
    * **Command:**
      ```bash
      sudo nmap -D RND:10 <TARGET_IP>
      ```

19. **Run Specific NSE Script Category (`--script`)**
    * **When to use:** Use this to run only brute-force scripts (or another chosen category) for enumeration.
    * **Command:**
      ```bash
      nmap --script=brute <TARGET_IP>
      ```

20. **Increase Verbosity (`-vv`)**
    * **When to use:** Use this to see more detailed live progress and output on the screen while scanning.
    * **Command:**
      ```bash
      nmap -vv <TARGET_IP>
      ```

21. **No Ping / Skip Host Discovery (`-Pn`)**
    * **When to use:** Use this to force a scan even if the target blocks ping requests (*Host seems down*).
    * **Command:**
      ```bash
      nmap -Pn <TARGET_IP>
      ```

22. **Save Output in All Formats (`-oA`)**
    * **When to use:** Use this to save the scan result into `.nmap`, `.gnmap`, and `.xml` files for notes and reporting.
    * **Command:**
      ```bash
      nmap -oA scan_result <TARGET_IP>
      ```

23. **Show Only Open Ports (`--open`)**
    * **When to use:** Use this to hide closed and filtered ports so only open ports are shown clearly.
    * **Command:**
      ```bash
      nmap --open <TARGET_IP>
      ```

24. **Minimum Packet Rate (`--min-rate`)**
    * **When to use:** Use this to send at least 1,000 packets per second to finish full port scans much faster.
    * **Command:**
      ```bash
      nmap -p- --min-rate=1000 <TARGET_IP>
      ```
