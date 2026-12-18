# 🛰️ Nmap Notes & Top Commands (Complete Cheatsheet)

## 📌 Basic Nmap Information
* **NSE (Nmap Scripting Engine):** It is the built-in script database of Nmap used for advanced discovery and vulnerability checks.
* **Script Language:** All individual scripts for network discovery, vulnerability detection, and exploitation are written in **Lua**.
* **Default Port Range:** By default, Nmap scans only the **top 1,000 TCP ports**.
* **Firewall & IDS Logs:** When you scan a target using Nmap, the victim's Firewall or Intrusion Detection System (IDS) can log your IP address.

---

## ⭐ The Golden Steps (Most Used in HTB Labs & Pentesting)
Whenever you get a new target IP in an HTB lab or pentest, follow these **3 steps**:

1. **Step 1 — Fast Full Port Scan (Find all open TCP ports):**
   `sudo nmap -p- --min-rate=1000 --open -Pn <IP>`

2. **Step 2 — Deep Service, Version & Default Script Scan on Found Ports:**
   `sudo nmap -sC -sV -p <PORT_1>,<PORT_2> -oA nmap_scan <IP>`

3. **Step 3 — Vulnerability Scan (Find open ports, services/versions, and known vulnerabilities): ⭐**
   `nmap -sV --script vuln <IP>`

> **Tip (Faster & Complete):** To scan all open ports faster, run this on the ports found in Step 1:
> `sudo nmap -p <PORT_1>,<PORT_2> -sV --script vuln <IP>`
> *(Note: This only checks built-in known scripts like `MS17-010`. Custom web bugs require manual enumeration.)*

---

## 🛠️ Nmap Flags & Commands (Complete List)

* **Service Version Detection (`-sV`)**
  * **Use:** Finds the software name and version running on open ports.
  * **Command:** `nmap -sV <IP>`

* **TCP SYN Stealth Scan (`-sS`)**
  * **Use:** Fast half-open scan that avoids creating a full TCP connection.
  * **Command:** `sudo nmap -sS <IP>`

* **TCP Connect Scan (`-sT`)**
  * **Use:** Completes a full 3-way TCP handshake to scan ports (used when you do not have root access).
  * **Command:** `nmap -sT <IP>`

* **UDP Port Scan (`-sU`)**
  * **Use:** Scans only UDP ports (like DNS 53, SNMP 161).
  * **Command:** `sudo nmap -sU <IP>`

* **Default NSE Scripts (`-sC`)**
  * **Use:** Runs default built-in Nmap scripts for extra enumeration.
  * **Command:** `nmap -sC <IP>`

* **OS Detection (`-O`)**
  * **Use:** Checks which Operating System (Linux or Windows) is running on the victim machine.
  * **Command:** `sudo nmap -O <IP>`

* **Host Discovery / Ping Sweep (`-sn`)**
  * **Use:** Checks which hosts are live/online without scanning ports.
  * **Command:** `nmap -sn <IP/24>`

* **Timing Templates (`-T0` to `-T5`)**
  * **Use:** Controls scan speed depending on the number you choose:
    * `nmap -T0 <IP>` → Very slow, avoids Firewall/IDS detection (Paranoid).
    * `nmap -T1 <IP>` → Very slow, low chance of firewall detection (Sneaky).
    * `nmap -T2 <IP>` → Slow, avoids overwhelming the target system (Polite).
    * `nmap -T3 <IP>` → Default setting with balanced speed (Normal).
    * `nmap -T4 <IP>` → Fast scan, highly popular for CTFs and practice labs (Aggressive).
    * `nmap -T5 <IP>` → Maximum speed, but easily detected by firewalls (Insane).

* **Aggressive Scan (`-A`)**
  * **Use:** Runs OS detection (`-O`), version scan (`-sV`), default scripts (`-sC`), and traceroute in one scan (very noisy).
  * **Command:** `sudo nmap -A <IP>`

* **Xmas Scan (`-sX`)**
  * **Use:** Sends packets with FIN, PSH, and URG flags set to bypass basic firewalls. *(Note: Works on Linux and macOS, but fails on Microsoft Windows.)*
  * **Command:** `sudo nmap -sX <IP>`

* **Null Scan (`-sN`)**
  * **Use:** Sends packets with no flags set (all headers are 0) to bypass basic firewalls.
  * **Command:** `sudo nmap -sN <IP>`

* **FIN Scan (`-sF`)**
  * **Use:** Sends only the FIN flag to bypass basic firewalls.
  * **Command:** `sudo nmap -sF <IP>`

* **Fast Scan (`-F`)**
  * **Use:** Scans only the top 100 most common ports for a quick check.
  * **Command:** `nmap -F <IP>`

* **All 65,535 Ports Scan (`-p-`)**
  * **Use:** Scans all 65,535 TCP ports on the target.
  * **Command:** `nmap -p- <IP>`

* **Scan a Range of Ports (`-p <start>-<end>`)**
  * **Use:** Scans only the ports within the given range.
  * **Command:** `nmap -p 1-1000 <IP>`

* **Scan Specific Ports (`-p`)**
  * **Use:** Scans only the exact port numbers you enter.
  * **Command:** `nmap -p 22,25,80 <IP>`

* **Decoy Scan (`-D`)**
  * **Use:** Hides your real IP by sending fake (decoy) IPs randomly alongside yours.
  * **Command:** `sudo nmap -D RND:10 <IP>`

* **Vulnerability Script Scan (`--script vuln`) ⭐ *(Important)***
  * **Use:** Runs Nmap's vulnerability detection scripts on open ports to find known CVEs and exploits (like `MS17-010`).
  * **Command:** `nmap -sV --script vuln <IP>`

* **Run Specific NSE Script Category (`--script`)**
  * **Use:** Runs only brute-force scripts (or another chosen category) for enumeration.
  * **Command:** `nmap --script=brute <IP>`

* **Increase Verbosity (`-vv`)**
  * **Use:** Shows more detailed live progress and output on the screen while scanning.
  * **Command:** `nmap -vv <IP>`

* **No Ping / Skip Host Discovery (`-Pn`)**
  * **Use:** Forces a scan even if the target blocks ping requests (*Host seems down*).
  * **Command:** `nmap -Pn <IP>`

* **Save Output in All Formats (`-oA`)**
  * **Use:** Saves the scan result into `.nmap`, `.gnmap`, and `.xml` files for notes and reporting.
  * **Command:** `nmap -oA scan_result <IP>`

* **Show Only Open Ports (`--open`)**
  * **Use:** Hides closed and filtered ports so only open ports are shown clearly.
  * **Command:** `nmap --open <IP>`

* **Minimum Packet Rate (`--min-rate`)**
  * **Use:** Sends at least 1,000 packets per second to finish full port scans much faster.
  * **Command:** `nmap -p- --min-rate=1000 <IP>`
