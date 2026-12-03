# ⚡ RustScan (Ultra-Fast Port Scanner + Nmap Integration)

`RustScan` is a modern, super-fast port scanner written in Rust. It scans all **65,535 ports in just a few seconds** and automatically pipes the discovered open ports straight into **Nmap** for deep service and script enumeration (`-sC -sV`).

---

## ⭐ The Golden Steps (Most Used in HTB Labs & CTFs)

Whenever you get a new target IP and want to find all open ports in under 10 seconds, run these **2 steps**:

1. **Step 1 — Fast All-Port Scan + Auto Nmap Enumeration (`-a`, `-b`, `--`):**
   ```bash
   rustscan -a <TARGET_IP> -b 1500 -- -sC -sV -oA rustscan_nmap
   ```

2. **Step 2 — Quick Port Discovery Only (Without Nmap):**
   ```bash
   rustscan -a <TARGET_IP> -g
   ```

---

## 🛠️ Top 8 Most Used Full Commands & Flags

1. **Basic All-Port Scan (`-a`)**
   * **When to use:** Use this to scan all 65,535 ports on a target IP (by default, RustScan automatically runs Nmap on found ports).
   * **Command:**
     ```bash
     rustscan -a <TARGET_IP>
     ```

2. **Pass Custom Flags to Nmap (`--`)**
   * **When to use:** Everything written after `--` is sent directly to Nmap—use this to run default scripts (`-sC`), version detection (`-sV`), and save output (`-oA`).
   * **Command:**
     ```bash
     rustscan -a <TARGET_IP> -- -sC -sV -oA nmap_scan
     ```

3. **Control Batch Size / Speed (`-b`)**
   * **When to use:** Use this to set how many ports are scanned at once (default is `4500`; lower it to `1000`–`1500` on slow VPNs or unstable HTB boxes so ports are not missed).
   * **Command:**
     ```bash
     rustscan -a <TARGET_IP> -b 1500 -- -sC -sV
     ```

4. **Set Timeout in Milliseconds (`-t`)**
   * **When to use:** Use this when the target is far away or lagging on VPN, increasing the wait time before marking a port closed (default is `1500` ms).
   * **Command:**
     ```bash
     rustscan -a <TARGET_IP> -t 3000 -- -sC -sV
     ```

5. **Greppable Output Only / Skip Nmap (`-g`)**
   * **When to use:** Use this when you only want a clean list of open ports (`10.129.x.x -> [22,80,445]`) without launching Nmap.
   * **Command:**
     ```bash
     rustscan -a <TARGET_IP> -g
     ```

6. **Scan Specific Ports (`-p`)**
   * **When to use:** Use this when you only want to check specific ports quickly instead of all 65,535.
   * **Command:**
     ```bash
     rustscan -a <TARGET_IP> -p 21,22,80,443,445
     ```

7. **Scan a Custom Port Range (`-r`)**
   * **When to use:** Use this to scan only a specific range of ports (such as the top 1,000 or 10,000 ports).
   * **Command:**
     ```bash
     rustscan -a <TARGET_IP> -r 1-10000
     ```

8. **Increase Open File Limit (`--ulimit`)**
   * **When to use:** Use this if Kali Linux shows a `"Too many open files"` error during high-speed scans.
   * **Command:**
     ```bash
     rustscan -a <TARGET_IP> --ulimit 5000 -- -sC -sV
     ```
     
