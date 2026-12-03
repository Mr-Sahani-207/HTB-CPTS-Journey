# 🔍 Dig (Domain Information Groper)

`dig` is a Linux command-line tool used to query DNS servers and find DNS records (IP addresses, mail servers, name servers, and hidden subdomains) of a target domain.

---

## ⭐ The Golden Steps (Most Used in HTB Labs & Pentesting)

Whenever Nmap shows **Port 53 (DNS)** open on a target, follow these **2 steps**:

1. **Step 1 — Check Name Servers (`NS`):**
   ```bash
   dig NS @<TARGET_IP> <domain.htb>
   ```

2. **Step 2 — Try DNS Zone Transfer (`axfr`) to dump all subdomains:**
   ```bash
   dig axfr @<TARGET_IP> <domain.htb>
   ```

---

## 🛠️ Top 9 Most Used Full Commands & Flags

1. **Query a Specific DNS Server (`@<DNS_IP>`)**
   * **When to use:** Use this in HTB labs or internal networks to ask the target's DNS server directly instead of your own internet DNS.
   * **Command:**
     ```bash
     dig @<TARGET_IP> <domain.htb>
     ```

2. **DNS Zone Transfer (`axfr`)**
   * **When to use:** Use this to steal the entire list of hidden subdomains and internal IPs if the target DNS server is misconfigured.
   * **Command:**
     ```bash
     dig axfr @<TARGET_IP> <domain.htb>
     ```

3. **Get Clean Short Output (`+short`)**
   * **When to use:** Use this when you want only the exact IP address or record without extra header text.
   * **Command:**
     ```bash
     dig +short <domain.com>
     ```

4. **Find IPv4 Address (`A` Record)**
   * **When to use:** Use this to find the main IPv4 address where the website or domain is hosted.
   * **Command:**
     ```bash
     dig A <domain.com>
     ```

5. **Find IPv6 Address (`AAAA` Record)**
   * **When to use:** Use this when the target server uses an IPv6 address instead of IPv4.
   * **Command:**
     ```bash
     dig AAAA <domain.com>
     ```

6. **Find Mail Servers (`MX` Record)**
   * **When to use:** Use this during footprinting to find the email servers handling emails for the target company.
   * **Command:**
     ```bash
     dig MX <domain.com>
     ```

7. **Find Name Servers (`NS` Record)**
   * **When to use:** Use this to see which servers manage the domain's DNS records (useful before attempting a Zone Transfer).
   * **Command:**
     ```bash
     dig NS <domain.com>
     ```

8. **Find Hidden Text & Verification Records (`TXT` Record)**
   * **When to use:** Use this to check SPF/DMARC security rules, cloud keys, or hidden clues saved inside DNS text records.
   * **Command:**
     ```bash
     dig TXT <domain.com>
     ```

9. **Reverse DNS Lookup (`-x`)**
   * **When to use:** Use this when you already have an IP address and want to find its domain name or hostname.
   * **Command:**
     ```bash
     dig -x <TARGET_IP> @<TARGET_IP>
     ```
     
