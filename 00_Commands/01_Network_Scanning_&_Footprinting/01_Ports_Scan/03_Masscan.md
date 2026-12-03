# 🚀 Masscan (Ultra-Fast Large-Scale Port Scanner)

`Masscan` is the fastest asynchronous TCP port scanner, capable of scanning large IP ranges and entire subnets in seconds. Unlike Nmap, it sends raw packets without waiting for replies, making it ideal for wide network sweeps (though on small HTB VPN labs, high rates can drop packets, so keep `--rate` moderate).

---

## ⭐ The Golden Steps (Most Used in Large Networks & Pentesting)

Whenever you need to quickly sweep a large subnet or scan all 65,535 ports at high speed, run these **2 steps**:

1. **Step 1 — Fast All-Port Scan with Controlled Rate (`-p1-65535`, `--rate`):**
   ```bash
   sudo masscan <TARGET_IP> -p1-65535 --rate=1000
   ```

2. **Step 2 — Feed Found Ports into Nmap for Service & Script Enumeration:**
   ```bash
   sudo nmap -sC -sV -p <FOUND_PORTS> -oA masscan_nmap <TARGET_IP>
   ```

---

## 🛠️ Top 8 Most Used Full Commands & Flags

1. **Scan All 65,535 Ports on a Target (`-p1-65535`)**
   * **When to use:** Use this to quickly discover every open TCP port across the full port range on an IP or subnet.
   * **Command:**
     ```bash
     sudo masscan <TARGET_IP> -p1-65535 --rate=1000
     ```

2. **Control Packet Transmission Speed (`--rate`)**
   * **When to use:** Use this to set how many packets per second Masscan sends (use `1000` for HTB/VPN stability, and `10000+` on fast internal corporate networks).
   * **Command:**
     ```bash
     sudo masscan <TARGET_IP>/24 -p80,443,445 --rate=5000
     ```

3. **Scan Specific Ports or Ranges (`-p`)**
   * **When to use:** Use this when hunting for specific common services (like Web, SMB, SSH, RDP) across an entire network range.
   * **Command:**
     ```bash
     sudo masscan 10.129.0.0/16 -p22,80,443,445,3389 --rate=2000
     ```

4. **Specify Network Interface (`-e`)**
   * **When to use:** Always use this on HTB/TryHackMe labs so Masscan sends packets through your VPN interface (`tun0`) instead of `eth0`.
   * **Command:**
     ```bash
     sudo masscan <TARGET_IP> -p1-65535 -e tun0 --rate=1000
     ```

5. **Grab Service Banners (`--banners`)**
   * **When to use:** Use this when you want Masscan to grab basic service banners (like HTTP/SSH headers) along with open ports.
   * **Command:**
     ```bash
     sudo masscan <TARGET_IP> -p80,22,21 --banners --rate=1000
     ```

6. **Save Results in Greppable / List / JSON Format (`-oG` / `-oL` / `-oJ`)**
   * **When to use:** Use `-oL` (simple list) or `-oG` (greppable) to save discovered ports cleanly so you can pass them straight to Nmap.
   * **Command:**
     ```bash
     sudo masscan <TARGET_IP> -p1-65535 --rate=1000 -oL open_ports.txt
     ```

7. **Exclude Specific IPs from Scanning (`--exclude`)**
   * **When to use:** Use this during real pentests when scanning a subnet to avoid out-of-scope or sensitive production servers.
   * **Command:**
     ```bash
     sudo masscan 10.10.10.0/24 -p1-1000 --exclude 10.10.10.1 --rate=2000
     ```

8. **Scan Top 100 Common Ports (`--top-ports`)**
   * **When to use:** Use this for an instant 2-second check of the most common ports across a large IP range.
   * **Command:**
     ```bash
     sudo masscan <TARGET_IP>/24 --top-ports 100 --rate=3000
     ```
     
