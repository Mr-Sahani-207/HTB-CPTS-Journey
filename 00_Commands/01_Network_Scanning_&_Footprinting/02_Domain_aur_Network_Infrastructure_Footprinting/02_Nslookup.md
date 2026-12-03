# 🌐 Nslookup (Name Server Lookup)

`nslookup` is a cross-platform command-line tool (available on both Linux and Windows) used to query DNS servers and find domain IP addresses, mail servers, name servers, and reverse DNS records.

---

## ⭐ The Golden Steps (Most Used in HTB Labs & Windows Compromised Boxes)

Whenever you get a shell on a Windows target or want a quick DNS check on Port 53, follow these **2 steps**:

1. **Step 1 — Query the Target's DNS Server Directly:**
   ```bash
   nslookup <domain.htb> <TARGET_IP>
   ```

2. **Step 2 — Check All DNS Records (`-type=any`):**
   ```bash
   nslookup -type=any <domain.htb> <TARGET_IP>
   ```

---

## 🛠️ Top 8 Most Used Full Commands & Flags

1. **Basic Domain to IP Lookup**
   * **When to use:** Use this for a quick check to find the IP address of any domain using your default DNS.
   * **Command:**
     ```bash
     nslookup <domain.com>
     ```

2. **Query a Specific DNS Server**
   * **When to use:** Use this in HTB labs or Active Directory networks to ask the target's DNS server directly instead of your internet DNS.
   * **Command:**
     ```bash
     nslookup <domain.htb> <TARGET_IP>
     ```

3. **Find IPv4 Address (`-type=a`)**
   * **When to use:** Use this when you specifically want the IPv4 address (`A` record) of a target domain.
   * **Command:**
     ```bash
     nslookup -type=a <domain.com>
     ```

4. **Find Mail Servers (`-type=mx`)**
   * **When to use:** Use this during footprinting to discover the mail servers handling emails for the target organization.
   * **Command:**
     ```bash
     nslookup -type=mx <domain.com>
     ```

5. **Find Name Servers (`-type=ns`)**
   * **When to use:** Use this to find which DNS servers are authoritative (in charge) for the target domain.
   * **Command:**
     ```bash
     nslookup -type=ns <domain.com>
     ```

6. **Find Hidden Text Records (`-type=txt`)**
   * **When to use:** Use this to inspect SPF/DMARC rules, verification tokens, or hidden notes stored inside DNS text records.
   * **Command:**
     ```bash
     nslookup -type=txt <domain.com>
     ```

7. **Dump All Available DNS Records (`-type=any`)**
   * **When to use:** Use this when you want to see all supported DNS records (`A`, `MX`, `NS`, `TXT`) in a single query.
   * **Command:**
     ```bash
     nslookup -type=any <domain.htb> <TARGET_IP>
     ```

8. **Reverse DNS Lookup (IP to Domain)**
   * **When to use:** Use this when you have an IP address from Nmap and want to find its hostname or domain name.
   * **Command:**
     ```bash
     nslookup <TARGET_IP> <TARGET_IP>
     ```
     
