# 🛰️ Nmap Notes & Top Commands (Complete Cheatsheet)

## 📌 Basic Nmap Information
* **NSE (Nmap Scripting Engine):** Built-in script database of Nmap used for advanced discovery and vulnerability checks.
* **Script Language:** All individual scripts for network discovery, vulnerability detection, and exploitation are written in Lua.
* **Default Port Range:** By default, Nmap scans only the top 1,000 TCP ports.
* **Firewall & IDS Logs:** Scanning a target using Nmap can log your IP address in the victim's Firewall or Intrusion Detection System (IDS).

---

## ⭐ The Golden Steps (Most Used in HTB Labs & Pentesting)
Whenever you get a new target IP in an HTB lab or pentest, follow these 3 steps:

**Step 1 — Fast Full Port Scan (Find all open TCP ports):**
sudo nmap -p- --min-rate=1000 --open -Pn <IP>

**Step 2 — Deep Service, Version & Default Script Scan on Found Ports:**
sudo nmap -sC -sV -p <PORT_1>,<PORT_2> -oA nmap_scan <IP>

**Step 3 — Vulnerability Scan (Open ports, services/versions & known vulnerabilities):**
nmap -sV --script vuln <IP>

**Step 3 (Alternative) — Vulnerability Scan on Specific Open Ports:**
sudo nmap -p <PORT_1>,<PORT_2> -sV --script vuln <IP>
(Note: This only checks built-in known scripts like MS17-010. Custom web bugs require manual enumeration.)

---

## 🛠️ Nmap Flags & Commands (Complete List)

* **Service Version Detection (-sV)** — Finds the software name and version running on open ports.
  nmap -sV <IP>

* **TCP SYN Stealth Scan (-sS)** — Fast half-open scan that avoids creating a full TCP connection.
  sudo nmap -sS <IP>

* **TCP Connect Scan (-sT)** — Completes a full 3-way TCP handshake (used when you do not have root access).
  nmap -sT <IP>

* **UDP Port Scan (-sU)** — Scans only UDP ports (like DNS 53, SNMP 161).
  sudo nmap -sU <IP>

* **Default NSE Scripts (-sC)** — Runs default built-in Nmap scripts for extra enumeration.
  nmap -sC <IP>

* **OS Detection (-O)** — Checks which Operating System (Linux or Windows) is running on the target.
  sudo nmap -O <IP>

* **Host Discovery / Ping Sweep (-sn)** — Checks which hosts are live/online without scanning ports.
  nmap -sn <IP/24>

* **Timing Templates (-T0 to -T5)** — Controls scan speed:
  nmap -T0 <IP>   # Paranoid (Very slow, avoids Firewall/IDS detection)
  nmap -T1 <IP>   # Sneaky (Very slow, low chance of detection)
  nmap -T2 <IP>   # Polite (Slow, avoids overwhelming target)
  nmap -T3 <IP>   # Normal (Default balanced speed)
  nmap -T4 <IP>   # Aggressive (Fast, popular for CTFs & labs)
  nmap -T5 <IP>   # Insane (Maximum speed, easily detected)

* **Aggressive Scan (-A)** — Runs OS detection (-O), version scan (-sV), default scripts (-sC), and traceroute in one scan.
  sudo nmap -A <IP>

* **Xmas Scan (-sX)** — Sends FIN, PSH, and URG flags to bypass basic firewalls (works on Linux/macOS, fails on Windows).
  sudo nmap -sX <IP>

* **Null Scan (-sN)** — Sends packets with no flags set to bypass basic firewalls.
  sudo nmap -sN <IP>

* **FIN Scan (-sF)** — Sends only the FIN flag to bypass basic firewalls.
  sudo nmap -sF <IP>

* **Fast Scan (-F)** — Scans only the top 100 most common ports.
  nmap -F <IP>

* **All 65,535 Ports Scan (-p-)** — Scans all 65,535 TCP ports.
  nmap -p- <IP>

* **Scan a Range of Ports** — Scans only the given port range.
  nmap -p 1-1000 <IP>

* **Scan Specific Ports (-p)** — Scans only the exact port numbers you enter.
  nmap -p 22,25,80 <IP>

* **Decoy Scan (-D)** — Hides your real IP by sending random fake (decoy) IPs alongside yours.
  sudo nmap -D RND:10 <IP>

* **Vulnerability Script Scan (--script vuln)** — Runs Nmap's vulnerability scripts to find known CVEs/exploits (like MS17-010).
  nmap -sV --script vuln <IP>

* **Specific NSE Script Category (--script)** — Runs only brute-force scripts (or another chosen category).
  nmap --script=brute <IP>

* **Increase Verbosity (-vv)** — Shows detailed live progress and output while scanning.
  nmap -vv <IP>

* **No Ping / Skip Host Discovery (-Pn)** — Forces a scan even if the target blocks ping requests.
  nmap -Pn <IP>

* **Save Output in All Formats (-oA)** — Saves scan result into .nmap, .gnmap, and .xml files.
  nmap -oA scan_result <IP>

* **Show Only Open Ports (--open)** — Hides closed and filtered ports.
  nmap --open <IP>

* **Minimum Packet Rate (--min-rate)** — Sends at least 1,000 packets per second to finish full port scans faster.
  nmap -p- --min-rate=1000 <IP>
