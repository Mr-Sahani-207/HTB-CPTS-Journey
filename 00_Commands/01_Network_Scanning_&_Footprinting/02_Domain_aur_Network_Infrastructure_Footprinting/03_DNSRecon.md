# 🛰️ DNSRecon (Automated DNS Enumeration)

`dnsrecon` is an automated Python-based DNS reconnaissance tool in Kali Linux. Instead of running multiple manual `dig` or `nslookup` queries, it automatically scans all standard DNS records, tests for Zone Transfers, performs Reverse DNS lookups, and brute-forces hidden subdomains in one command.

---

## ⭐ The Golden Steps (Most Used in HTB Labs & Pentesting)

Whenever you find **Port 53 (DNS)** open on a target, run these **2 steps**:

1. **Step 1 — Standard DNS Scan + Auto Zone Transfer (`-d` & `-n`):**
   ```bash
   dnsrecon -d <domain.htb> -n <TARGET_IP>
   ```

2. **Step 2 — Brute-Force Hidden Subdomains Using a Wordlist (`-t brt`):**
   ```bash
   dnsrecon -d <domain.htb> -n <TARGET_IP> -D /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt -t brt
   ```

---

## 🛠️ Top 7 Most Used Full Commands & Flags

1. **Standard Enumeration & Automatic Zone Transfer (`-d` & `-n`)**
   * **When to use:** Always run this first on a target domain—it automatically dumps `SOA`, `NS`, `A`, `AAAA`, `MX`, `TXT`, `SRV` records and tests Zone Transfer (`AXFR`) on every Name Server.
   * **Command:**
     ```bash
     dnsrecon -d <domain.htb> -n <TARGET_IP>
     ```

2. **Force DNS Zone Transfer Only (`-t axfr`)**
   * **When to use:** Use this when you specifically want to test if the target DNS server allows a full Zone Transfer (`AXFR`).
   * **Command:**
     ```bash
     dnsrecon -d <domain.htb> -n <TARGET_IP> -t axfr
     ```

3. **Subdomain Brute-Force (`-t brt` & `-D`)**
   * **When to use:** Use this when Zone Transfer fails and you want to discover hidden subdomains (like `dev.domain.htb` or `admin.domain.htb`) using a wordlist.
   * **Command:**
     ```bash
     dnsrecon -d <domain.htb> -n <TARGET_IP> -D /usr/share/wordlists/seclists/Discovery/DNS/subdomains-top1million-5000.txt -t brt
     ```

4. **Reverse DNS Lookup Over an IP Range (`-t rvl` & `-r`)**
   * **When to use:** Use this when you have a network subnet (like `10.129.72.0/24`) and want to find hostnames for all live IPs in that range.
   * **Command:**
     ```bash
     dnsrecon -r 10.129.72.0/24 -n <TARGET_IP> -t rvl
     ```

5. **Google / Bing Search Engine Subdomain Scraping (`-t goo` / `-t bing`)**
   * **When to use:** Use this during passive OSINT on public websites to find subdomains indexed by search engines without touching the target directly.
   * **Command:**
     ```bash
     dnsrecon -d <domain.com> -t bing
     ```

6. **Zone Walking Using NSEC Records (`-t zonewalk`)**
   * **When to use:** Use this when DNSSEC is enabled on a target domain to walk through `NSEC` records and uncover valid subdomains.
   * **Command:**
     ```bash
     dnsrecon -d <domain.com> -t zonewalk
     ```

7. **Save Output to JSON / CSV / XML File (`-j` / `-c` / `-x`)**
   * **When to use:** Use this during real pentests or big HTB machines to save all discovered DNS records cleanly for your report.
   * **Command:**
     ```bash
     dnsrecon -d <domain.htb> -n <TARGET_IP> -j dns_results.json
     ```
     
