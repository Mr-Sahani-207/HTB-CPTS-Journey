# 🕵️ enum4linux (Automated Windows & Samba SMB Enumeration)

`enum4linux` is an automated enumeration tool in Kali Linux used to extract deep information from Windows and Samba machines over **SMB and RPC (Ports 139 & 445)**. Instead of running multiple manual queries, it automatically dumps usernames, groups, network shares, password policies, and OS info in one scan.

---

## ⭐ The Golden Steps (Most Used in HTB Labs & Pentesting)

Whenever Nmap shows **Ports 139 or 445 (SMB)** open on a target, run these **2 steps**:

1. **Step 1 — Full Automated Enumeration (`-a`):**
   ```bash
   enum4linux -a <TARGET_IP>
   ```

2. **Step 2 — Full Scan Using Valid Credentials (`-a`, `-u`, `-p`):**
   ```bash
   enum4linux -a -u "<username>" -p "<password>" <TARGET_IP>
   ```

---

## 🛠️ Top 8 Most Used Full Commands & Flags

1. **Do Everything / Full Automated Scan (`-a`)**
   * **When to use:** Always run this first when Port 445 is open—it runs user enumeration (`-U`), share enumeration (`-S`), group listing (`-G`), password policy (`-P`), and OS info (`-o`) all at once.
   * **Command:**
     ```bash
     enum4linux -a <TARGET_IP>
     ```

2. **Enumerate with Valid Username & Password (`-u` & `-p`)**
   * **When to use:** Use this when anonymous/null login fails or when you already found valid credentials and want to see restricted users and shares.
   * **Command:**
     ```bash
     enum4linux -a -u "<username>" -p "<password>" <TARGET_IP>
     ```

3. **Get List of Valid Users Only (`-U`)**
   * **When to use:** Use this to quickly dump valid domain/local usernames (great for building a user list for password spraying or brute-forcing).
   * **Command:**
     ```bash
     enum4linux -U <TARGET_IP>
     ```

4. **Get List of Shared Folders Only (`-S`)**
   * **When to use:** Use this to list all SMB network shares and automatically test which ones allow anonymous read/write access.
   * **Command:**
     ```bash
     enum4linux -S <TARGET_IP>
     ```

5. **Get Password Policy (`-P`)**
   * **When to use:** Use this before brute-forcing passwords so you know the minimum password length and account lockout threshold (to avoid locking out user accounts!).
   * **Command:**
     ```bash
     enum4linux -P <TARGET_IP>
     ```

6. **Get Groups & Group Members (`-G`)**
   * **When to use:** Use this to find high-value groups like `Domain Admins`, `Administrators`, or `Remote Desktop Users` and see which users belong to them.
   * **Command:**
     ```bash
     enum4linux -G <TARGET_IP>
     ```

7. **RID Cycling to Find Hidden Users (`-r`)**
   * **When to use:** Use this when standard user listing (`-U`) is blocked—it brute-forces Relative IDs (RIDs) to uncover hidden local and domain user accounts.
   * **Command:**
     ```bash
     enum4linux -r <TARGET_IP>
     ```

8. **Modern Faster Version (`enum4linux-ng`)**
   * **When to use:** Use `enum4linux-ng` (the next-gen Python rewrite) for cleaner, faster output and easy JSON/YAML report exports.
   * **Command:**
     ```bash
     enum4linux-ng -A <TARGET_IP> -oA enum_smb
     ```
     
