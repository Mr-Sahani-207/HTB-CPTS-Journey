# 🔎 Subfinder (Passive Subdomain Enumeration)

`subfinder` is a fast passive subdomain discovery tool by ProjectDiscovery. It collects valid subdomains of a target domain from public sources (SSL certificate logs, search engines, Censys, Shodan, VirusTotal) without sending any direct traffic to the target server.

*(Note: Because it uses public internet sources, it is used on real-world/bug bounty domains rather than offline `.htb` lab machines.)*

---

## ⭐ The Golden Steps (Most Used in Bug Bounty & Real-World Recon)

Whenever you start recon on a public target domain, run these **2 steps**:

1. **Step 1 — Silent Subdomain Scan & Save to File (`-d`, `-silent`, `-o`):**
   ```bash
   subfinder -d <domain.com> -silent -o subdomains.txt
   ```

2. **Step 2 — Pipe Live Subdomains Directly into `httpx` to Find Active Websites:**
   ```bash
   subfinder -d <domain.com> -silent | httpx -silent -o live_sites.txt
   ```

---

## 🛠️ Top 8 Most Used Full Commands & Flags

1. **Basic Subdomain Discovery (`-d`)**
   * **When to use:** Use this for a quick scan to find all publicly known subdomains of a single target domain.
   * **Command:**
     ```bash
     subfinder -d <domain.com>
     ```

2. **Clean Silent Output (`-silent`)**
   * **When to use:** Use this to hide the banner and extra info so only clean subdomain names print (essential when piping output to other tools like `httpx` or `nuclei`).
   * **Command:**
     ```bash
     subfinder -d <domain.com> -silent
     ```

3. **Save Results to a Text File (`-o`)**
   * **When to use:** Use this to save all discovered subdomains into a clean file for further scanning or reporting.
   * **Command:**
     ```bash
     subfinder -d <domain.com> -silent -o subdomains.txt
     ```

4. **Deep Scan Using All Sources (`-all`)**
   * **When to use:** Use this when you want maximum subdomain coverage by querying every available passive source (slightly slower than default).
   * **Command:**
     ```bash
     subfinder -d <domain.com> -all -silent -o all_subdomains.txt
     ```

5. **Scan Multiple Domains from a List (`-dL`)**
   * **When to use:** Use this when you have a target company with multiple root domains saved in a file (`domains.txt`).
   * **Command:**
     ```bash
     subfinder -dL domains.txt -silent -o all_subs.txt
     ```

6. **Recursive Subdomain Enumeration (`-recursive`)**
   * **When to use:** Use this to find deeper sub-subdomains (like `api.dev.domain.com`) by only using sources that support recursive discovery.
   * **Command:**
     ```bash
     subfinder -d <domain.com> -recursive -silent
     ```

7. **Filter Out Specific Subdomains (`-f` / `-m`)**
   * **When to use:** Use `-f` to exclude out-of-scope subdomains (like `blog.domain.com`) or `-m` to only match specific keywords (like `dev` or `api`).
   * **Command:**
     ```bash
     subfinder -d <domain.com> -f blog.domain.com -silent
     ```

8. **Use Custom DNS Resolvers (`-r`)**
   * **When to use:** Use this when your ISP DNS is slow or blocking queries, forcing `subfinder` to use fast public resolvers like Cloudflare (`1.1.1.1`) or Google (`8.8.8.8`).
   * **Command:**
     ```bash
     subfinder -d <domain.com> -r 1.1.1.1,8.8.8.8 -silent
     ```
     
