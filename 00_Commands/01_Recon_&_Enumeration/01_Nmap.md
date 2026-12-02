# 🔍 Nmap Cheatsheet: Top 20 Easy Commands & Golden Steps

A simple guide of the most useful Nmap commands to scan networks, find open ports, and check running services.

---

## ⭐ The Golden Steps (Most Used in Labs & Real Work)

Whenever you get a new target IP, just run these **2 commands**:

1. **Step 1 — Find all open ports fast:**
   
       nmap -p- --min-rate=1000 -T4 <IP>

2. **Step 2 — Check details of those open ports and save the result:**
   
       nmap -sC -sV -p <port1,port2,port3> -oA scan_result <IP>

---

## 🛠️ Top 20 Important Nmap Commands

### 1. Basic & Live System Scans
1. **Find Live Systems (Ping Scan)**
   - **Use:** Checks which computers are turned ON in a network without scanning ports.
   - **Command:** `nmap -sn 10.129.72.0/24`

2. **Scan Without Ping (Skip Host Check)**
   - **Use:** Forces Nmap to scan even if the target blocks ping (`Host seems down`).
   - **Command:** `nmap -Pn <IP>`

3. **Fast Top 100 Ports Scan**
   - **Use:** Quickly checks only the 100 most common ports.
   - **Command:** `nmap -F <IP>`

4. **Normal Top 1,000 Ports Scan**
   - **Use:** Runs a standard scan on the top 1,000 ports.
   - **Command:** `nmap <IP>`

---

### 2. Port & Protocol Scans
5. **Fast Stealth Scan (Needs Root)**
   - **Use:** Fast port scan that does not make a full connection.
   - **Command:** `sudo nmap -sS <IP>`

6. **Normal Connect Scan (No Root Needed)**
   - **Use:** Full connection scan when you do not have `sudo` access.
   - **Command:** `nmap -sT <IP>`

7. **Scan All 65,535 Ports**
   - **Use:** Checks every single port so no hidden port is missed.
   - **Command:** `nmap -p- --min-rate=1000 -T4 <IP>`

8. **Scan Selected Ports Only**
   - **Use:** Scans only the exact port numbers you type.
   - **Command:** `nmap -p 21,22,80,445,8080 <IP>`

9. **Scan Top UDP Ports**
   - **Use:** Checks common UDP services like DNS (53) and SNMP (161).
   - **Command:** `sudo nmap -sU --top-ports 20 <IP>`

---

### 3. Software Version & OS Check
10. **Check Software Version**
    - **Use:** Finds the exact software name and version running on open ports.
    - **Command:** `nmap -sV <IP>`

11. **Run Default Helper Scripts**
    - **Use:** Runs built-in scripts to get extra details (like FTP or SMB info).
    - **Command:** `nmap -sC <IP>`

12. **Full Info Scan (All-in-One)**
    - **Use:** Checks versions (`-sV`), runs scripts (`-sC`), and guesses the OS (`-O`) together.
    - **Command:** `sudo nmap -A <IP>`

13. **Check Operating System (OS)**
    - **Use:** Guesses if the target is running Linux or Windows.
    - **Command:** `sudo nmap -O <IP>`

---

### 4. Security & Weakness Scripts
14. **Check for Known Bugs (Vuln Scan)**
    - **Use:** Checks if the open services have any known security bugs.
    - **Command:** `nmap --script vuln -p <open_ports> <IP>`

15. **Find Hidden Web Folders**
    - **Use:** Searches for common website folders and files on port 80 or 443.
    - **Command:** `nmap --script http-enum -p 80,443 <IP>`

16. **Check Shared Folders & SMB Bugs**
    - **Use:** Lists shared folders and checks for common Windows SMB bugs.
    - **Command:** `nmap --script smb-enum-shares,smb-vuln* -p 139,445 <IP>`

---

### 5. Speed, Clean Output & Saving Files
17. **Fast Scan Speed**
    - **Use:** Makes the Nmap scan run faster (`T4` is best for practice labs).
    - **Command:** `nmap -T4 <IP>`

18. **Show Open Ports Only**
    - **Use:** Hides closed ports from the screen so the output is easy to read.
    - **Command:** `nmap --open <IP>`

19. **Bypass Basic Firewall (Use Port 53)**
    - **Use:** Sends scan packets from port 53 (DNS) to pass basic firewalls.
    - **Command:** `sudo nmap -Pn -g 53 <IP>`

20. **Save Scan Output to Files**
    - **Use:** Saves your scan results into files (`.nmap`, `.gnmap`, `.xml`) for later use.
    - **Command:** `nmap -sC -sV -oA scan_result <IP>`
