
# 📁 FTP (File Transfer Protocol Enumeration & File Access)

`ftp` is a built-in Linux command-line client used to connect to **FTP servers (Port 21)**. Pentesters use it to test for **Anonymous login** (no password required), browse hidden directories, download sensitive config/backup files, and upload web shells or payloads when write access is allowed.

---

## ⭐ The Golden Steps (Most Used in HTB Labs & Pentesting)

Whenever Nmap shows **Port 21 (FTP)** open on a target, run these **2 steps**:

1. **Step 1 — Connect to the FTP Server (`ftp`):**
   ```bash
   ftp <TARGET_IP>
   ```
   *(When prompted for Name, type `anonymous` and press Enter; for Password, press Enter or type `anonymous@`.)*

2. **Step 2 — Enable Binary Mode & Download All Files (`binary`, `prompt off`, `mget *`):**
   ```bash
   binary
   prompt off
   mget *
   ```

---

## 🛠️ Top 8 Most Used Full Commands & Interactive Flags

1. **Basic FTP Connection (`ftp <IP>`)**
   * **When to use:** Always run this first when Port 21 is open to test if `anonymous` login or valid credentials work.
   * **Command:**
     ```bash
     ftp <TARGET_IP>
     ```

2. **Connect to a Non-Standard FTP Port (`ftp <IP> <PORT>`)**
   * **When to use:** Use this when Nmap finds an FTP service running on a custom port (like `2121`) instead of default port `21`.
   * **Command:**
     ```bash
     ftp <TARGET_IP> 2121
     ```

3. **Enable Passive Mode (`-p`)**
   * **When to use:** Use this when directory listing (`ls`) hangs or fails due to firewall/NAT restrictions on your VPN connection.
   * **Command:**
     ```bash
     ftp -p <TARGET_IP>
     ```

4. **Download Everything Recursively with `wget` (`wget -m`)**
   * **When to use:** Use this one-liner instead of interactive `ftp` when an anonymous FTP server has dozens of nested folders and you want to mirror all files automatically.
   * **Command:**
     ```bash
     wget -m --no-passive ftp://anonymous:anonymous@<TARGET_IP>
     ```

5. **Download Everything with `wget` Using Valid Credentials**
   * **When to use:** Use this when you have a username and password and want to download the entire FTP directory tree in one command.
   * **Command:**
     ```bash
     wget -m ftp://<username>:<password>@<TARGET_IP>
     ```

6. **Nmap Automated FTP Enumeration Script (`--script`)**
   * **When to use:** Use this to automatically check for anonymous login, FTP bounce attacks, and known FTP backdoors/vulnerabilities.
   * **Command:**
     ```bash
     nmap -p 21 --script=ftp-anon,ftp-syst,ftp-vuln* <TARGET_IP>
     ```

7. **Essential Interactive Commands Inside `ftp>` Prompt**
   * **When to use:** Once logged into the `ftp>` shell, use these commands to inspect and transfer files:
     * `ls -la` → List all files, folders, and hidden dotfiles (`.htaccess`, `.ssh`).
     * `cd <folder>` → Move into a directory.
     * `binary` → **Always run this before downloading/uploading** executables, ZIPs, or images so they do not get corrupted.
     * `get <filename>` → Download a single file from the target to your Kali machine.
     * `put <filename>` → Upload a file (like a PHP web shell) from Kali to the target server.
     * `prompt off` + `mget *` → Download multiple files at once without being asked `"y/n"` for every single file.
     * `bye` or `exit` → Close the FTP connection.

8. **Brute-Force FTP Login with Hydra (`hydra`)**
   * **When to use:** Use this when anonymous login is disabled and you have a valid username or user list to test passwords against Port 21.
   * **Command:**
     ```bash
     hydra -l <username> -P /usr/share/wordlists/rockyou.txt ftp://<TARGET_IP>
     ```
