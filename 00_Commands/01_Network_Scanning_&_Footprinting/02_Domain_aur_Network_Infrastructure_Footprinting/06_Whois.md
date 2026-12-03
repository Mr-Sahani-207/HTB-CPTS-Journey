# 📋 Whois (Domain & IP Ownership Lookup)

`whois` is a passive reconnaissance command-line tool in Linux used to query public WHOIS databases. It reveals who owns a domain name or IP block, which company registered it, registration/expiry dates, Name Servers, and sometimes admin contact emails or phone numbers without touching the target server.

*(Note: Like `subfinder` and `theHarvester`, `whois` works on public internet domains and IP addresses rather than offline `.htb` lab machines.)*

---

## ⭐ The Golden Steps (Most Used in Passive Recon & Pentesting)

Whenever you begin passive footprinting on a public target domain or IP address, run these **2 steps**:

1. **Step 1 — Check Domain Registration, Owner & Name Servers:**
   ```bash
   whois <domain.com>
   ```

2. **Step 2 — Check IP Address Owner / Hosting Provider (ASN & NetRange):**
   ```bash
   whois <TARGET_IP>
   ```

---

## 🛠️ Top 7 Most Used Full Commands & Flags

1. **Basic Domain WHOIS Lookup**
   * **When to use:** Use this first on any public domain to see the registrar (e.g., GoDaddy, Namecheap), creation/expiry dates, Name Servers, and registrant organization.
   * **Command:**
     ```bash
     whois <domain.com>
     ```

2. **IP Address / Netblock Ownership Lookup**
   * **When to use:** Use this when you have a public IP address and want to find out which company, cloud provider (AWS, Cloudflare, DigitalOcean), or ISP owns that IP range.
   * **Command:**
     ```bash
     whois <TARGET_IP>
     ```

3. **Filter Only Name Servers & Important Lines (`grep`)**
   * **When to use:** Use this when a `whois` output is huge and you only want to quickly extract Name Servers, emails, or organization names.
   * **Command:**
     ```bash
     whois <domain.com> | grep -iE "Name Server|Org|Registrar|Email"
     ```

4. **Query a Specific WHOIS Server (`-h`)**
   * **When to use:** Use this when the default WHOIS server lacks details for a specific country code TLD (like `.in`, `.uk`, or `.io`) and you want to query that registry directly.
   * **Command:**
     ```bash
     whois -h whois.registry.in <domain.in>
     ```

5. **Hide Legal Disclaimers (`-H`)**
   * **When to use:** Use this flag to strip out the long legal notices at the bottom of WHOIS responses so the output stays short and readable.
   * **Command:**
     ```bash
     whois -H <domain.com>
     ```

6. **Query a Specific Port (`-p`)**
   * **When to use:** Use this when connecting to a custom or non-standard WHOIS server running on a port other than the default port `43`.
   * **Command:**
     ```bash
     whois -h <whois_server> -p 43 <domain.com>
     ```

7. **Save WHOIS Output to a Report File (`>`)**
   * **When to use:** Use this during real-world pentests or bug bounty recon to save the full ownership record for your scope verification and report.
   * **Command:**
     ```bash
     whois -H <domain.com> > whois_info.txt
     ```
     
