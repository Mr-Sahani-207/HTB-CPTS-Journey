# 🔍 Nmap Notes & Top 27 Commands (Complete Cheatsheet)

## 📌 Basic Nmap Information
1. **NSE (Nmap Scripting Engine):** It is the script database of Nmap.
2. **Script Language:** All individual scripts for network discovery, vulnerability detection, and exploitation are written in **Lua**.
3. **Default Port Range:** By default, Nmap scans only the **top 1,000 TCP ports**.
4. **Firewall & IDS Logs:** When you scan a target using Nmap, the victim's Firewall or Intrusion Detection System (IDS) can log your IP address.

---

## 🛠️ Nmap Flags & Commands (5 to 27)

5. **Service Version Detection (`-sV`)**
   - **Command:** `nmap -sV <IP>`
   - **Use:** Finds the software name and version running on open ports.

6. **TCP SYN Stealth Scan (`-sS`)**
   - **Command:** `sudo nmap -sS <IP>`
   - **Use:** Fast half-open scan that avoids creating a full TCP connection.

7. **TCP Connect Scan (`-sT`)**
   - **Command:** `nmap -sT <IP>`
   - **Use:** Completes a full 3-way TCP handshake to scan ports (used when you do not have root access).

8. **UDP Port Scan (`-sU`)**
   - **Command:** `sudo nmap -sU <IP>`
   - **Use:** Scans only UDP ports (like DNS 53, SNMP 161).

9. **Default NSE Scripts (`-sC`)**
   - **Command:** `nmap -sC <IP>`
   - **Use:** Runs default built-in Nmap scripts for extra enumeration.

10. **OS Detection (`-O`)**
    - **Command:** `sudo nmap -O <IP>`
    - **Use:** Checks which Operating System (Linux or Windows) is running on the victim machine.

11. **Host Discovery / Ping Sweep (`-sn`)**
    - **Command:** `nmap -sn <IP/24>`
    - **Use:** Checks which hosts are live/online without scanning ports.

12. **Timing Templates (`-T0` to `-T5`)**
    - **Use:** Controls scan speed depending on the number you choose:
      - `nmap -T0 <IP>` → Very slow, avoids Firewall/IDS detection (Paranoid).
      - `nmap -T1 <IP>` → Very slow, low chance of firewall detection (Sneaky).
      - `nmap -T2 <IP>` → Slow, avoids overwhelming the target system (Polite).
      - `nmap -T3 <IP>` → Default setting with balanced speed (Normal).
      - `nmap -T4 <IP>` → Fast scan, highly popular for CTFs and practice labs (Aggressive).
      - `nmap -T5 <IP>` → Maximum speed, but easily detected by firewalls (Insane).

13. **Aggressive Scan (`-A`)**
    - **Command:** `sudo nmap -A <IP>`
    - **Use:** Runs OS detection (`-O`), version scan (`-sV`), default scripts (`-sC`), and traceroute in one scan (very noisy).

14. **Xmas Scan (`-sX`)**
    - **Command:** `sudo nmap -sX <IP>`
    - **Use:** Sends packets with **FIN, PSH, and URG** flags set to bypass basic firewalls.
    - *Note:* Works on **Linux and macOS**, but fails on **Microsoft Windows**.

15. **Null Scan (`-sN`)**
    - **Command:** `sudo nmap -sN <IP>`
    - **Use:** Sends packets with **no flags set (all headers are 0)** to bypass basic firewalls.

16. **FIN Scan (`-sF`)**
    - **Command:** `sudo nmap -sF <IP>`
    - **Use:** Sends only the **FIN flag** to bypass basic firewalls.

17. **Fast Scan (`-F`)**
    - **Command:** `nmap -F <IP>`
    - **Use:** Scans only the top 100 most common ports for a quick check.

18. **All 65,535 Ports Scan (`-p-`)**
    - **Command:** `nmap -p- <IP>`
    - **Use:** Scans all 65,535 TCP ports on the target.

19. **Scan a Range of Ports (`-p <start>-<end>`)**
    - **Command:** `nmap -p 1-1000 <IP>`
    - **Use:** Scans only the ports within the given range.

20. **Scan Specific Ports (`-p`)**
    - **Command:** `nmap -p 22,25,80 <IP>`
    - **Use:** Scans only the exact port numbers you enter.

21. **Decoy Scan (`-D`)**
    - **Command:** `sudo nmap -D RND:10 <IP>`
    - **Use:** Hides your real IP by sending fake (decoy) IPs randomly alongside yours.

22. **Run Specific NSE Script Category (`--script`)**
    - **Command:** `nmap --script=brute <IP>`
    - **Use:** Runs only brute-force scripts for enumeration.

23. **Increase Verbosity (`-vv`)**
    - **Command:** `nmap -vv <IP>`
    - **Use:** Shows more detailed live progress and output on the screen while scanning.

24. **No Ping / Skip Host Discovery (`-Pn`)**
    - **Command:** `nmap -Pn <IP>`
    - **Use:** Forces a scan even if the target blocks ping requests (`Host seems down`).

25. **Save Output in All Formats (`-oA`)**
    - **Command:** `nmap -oA scan_result <IP>`
    - **Use:** Saves the scan result into `.nmap`, `.gnmap`, and `.xml` files for notes and reporting.

26. **Show Only Open Ports (`--open`)**
    - **Command:** `nmap --open <IP>`
    - **Use:** Hides closed and filtered ports so only open ports are shown clearly.

27. **Minimum Packet Rate (`--min-rate`)**
    - **Command:** `nmap -p- --min-rate=1000 <IP>`
    - **Use:** Sends at least 1,000 packets per second to finish full port scans much faster.
