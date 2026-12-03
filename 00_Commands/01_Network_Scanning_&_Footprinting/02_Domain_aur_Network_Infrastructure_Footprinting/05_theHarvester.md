# 🌾 theHarvester (OSINT Email, Subdomain & Employee Recon)

`theHarvester` is an Open-Source Intelligence (OSINT) command-line tool in Kali Linux. It gathers **email addresses, employee names, subdomains, IP addresses, and public URLs** related to a target domain from public search engines and databases without sending direct traffic to the target.

*(Note: Like `subfinder`, it works on public internet domains for real-world recon/OSINT rather than offline `.htb` lab machines.)*

---

## ⭐ The Golden Steps (Most Used in OSINT & Real-World Recon)

Whenever you start passive OSINT on a company domain, run these **2 steps**:

1. **Step 1 — Gather Emails & Subdomains from Free Search Engines (`-d`, `-b`, `-l`):**
   ```bash
   theHarvester -d <domain.com> -l 500 -b bing,brave,duckduckgo,crtsh
   ```

2. **Step 2 — Save All Harvested Emails & Subdomains to a File (`-f`):**
   ```bash
   theHarvester -d <domain.com> -l 500 -b all -f harvest_report
   ```

---

## 🛠️ Top 7 Most Used Full Commands & Flags

1. **Basic OSINT Scan with Specific Sources (`-d` & `-b`)**
   * **When to use:** Use this to quickly pull emails, hosts, and subdomains from fast, free sources without needing API keys.
   * **Command:**
     ```bash
     theHarvester -d <domain.com> -b bing,crtsh,duckduckgo
     ```

2. **Deep Scan Using All Available Sources (`-b all`)**
   * **When to use:** Use this when you want maximum coverage across all supported search engines, certificate logs, and threat intelligence feeds.
   * **Command:**
     ```bash
     theHarvester -d <domain.com> -b all
     ```

3. **Limit Number of Search Results (`-l`)**
   * **When to use:** Use this to control how many search results `theHarvester` processes (e.g., `200` for quick checks or `500` for deeper scans).
   * **Command:**
     ```bash
     theHarvester -d <domain.com> -l 300 -b bing
     ```

4. **Save Results to HTML & JSON/XML Files (`-f`)**
   * **When to use:** Use this to export all discovered emails, IPs, and subdomains into clean report files (`harvest_report.html` and `harvest_report.json`).
   * **Command:**
     ```bash
     theHarvester -d <domain.com> -b bing,crtsh -f harvest_report
     ```

5. **Enable Active DNS Brute-Force (`-c`)**
   * **When to use:** Use this when you also want `theHarvester` to actively brute-force common subdomains using its built-in wordlist (noisy—touches target DNS).
   * **Command:**
     ```bash
     theHarvester -d <domain.com> -b crtsh -c
     ```

6. **Resolve Discovered Hostnames to IP Addresses (`-n`)**
   * **When to use:** Use this to perform DNS queries on all found subdomains so you get their exact IP addresses alongside their names.
   * **Command:**
     ```bash
     theHarvester -d <domain.com> -b bing,crtsh -n
     ```

7. **Use a Custom DNS Server (`-e`)**
   * **When to use:** Use this when your default DNS is slow or blocked, pointing `theHarvester` to a fast public resolver like `8.8.8.8` or `1.1.1.1`.
   * **Command:**
     ```bash
     theHarvester -d <domain.com> -b crtsh -e 8.8.8.8
     ```
     
