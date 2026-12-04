# 📂 smbclient (SMB / Network Share Enumeration & File Access)

`smbclient` is a Linux command-line tool (similar to an FTP client) used to connect to Windows and Samba shared folders over **SMB (Ports 139 / 445)**. Pentesters use it to list available network shares, test for anonymous/guest access, and download sensitive files or credentials.

---

## ⭐ The Golden Steps (Most Used in HTB Labs & Pentesting)

Whenever Nmap shows **Port 445 (SMB)** open on a target, run these **2 steps**:

1. **Step 1 — List All Shared Folders Without a Password (`-L` & `-N`):**
   ```bash
   smbclient -L //<TARGET_IP>/ -N
   ```

2. **Step 2 — Connect to a Found Share Anonymously:**
   ```bash
   smbclient //<TARGET_IP>/<SHARE_NAME> -N
   ```

---

## 🛠️ Top 8 Most Used Full Commands & Flags

1. **List All Available Shares Anonymously (`-L` & `-N`)**
   * **When to use:** Always run this first when Port 445 is open—`-L` lists all shared folders on the target, and `-N` tries a null/anonymous login without asking for a password.
   * **Command:**
     ```bash
     smbclient -L //<TARGET_IP>/ -N
     ```

2. **Connect to a Specific Share Without Password (`-N`)**
   * **When to use:** Use this to enter an open share (like `WorkShares`, `Public`, or `IPC$`) that allows anonymous/guest access.
   * **Command:**
     ```bash
     smbclient //<TARGET_IP>/<SHARE_NAME> -N
     ```

3. **Connect Using a Valid Username & Password (`-U`)**
   * **When to use:** Use this once you find valid credentials (or want to test a username with a blank password).
   * **Command:**
     ```bash
     smbclient //<TARGET_IP>/<SHARE_NAME> -U <username>
     ```

4. **Connect Using Domain + Username (`-U` & `-W`)**
   * **When to use:** Use this in Active Directory environments where you need to specify the domain name along with the username.
   * **Command:**
     ```bash
     smbclient //<TARGET_IP>/<SHARE_NAME> -W <DOMAIN> -U <username>
     ```

5. **Connect Using an NTLM Password Hash / Pass-the-Hash (`--pw-nt-hash`)**
   * **When to use:** Use this when you dumped a user's NTLM hash instead of their plaintext password and want to authenticate directly.
   * **Command:**
     ```bash
     smbclient //<TARGET_IP>/<SHARE_NAME> -U <username> --pw-nt-hash <NTLM_HASH>
     ```

6. **Run Commands Directly Without Interactive Prompt (`-c`)**
   * **When to use:** Use this to quickly list files or download a file in a single one-liner without entering the `smb: \>` shell.
   * **Command:**
     ```bash
     smbclient //<TARGET_IP>/<SHARE_NAME> -N -c "ls"
     ```

7. **Force Specific SMB Protocol Version (`-m`)**
   * **When to use:** Use this on older Windows/Linux machines where modern SMB negotiation fails (e.g., forcing `SMB2` or `NT1` for SMBv1).
   * **Command:**
     ```bash
     smbclient -L //<TARGET_IP>/ -N -m SMB2
     ```

8. **Essential Interactive Commands Inside `smb: \>` Prompt**
   * **When to use:** Once connected inside an SMB share, use these commands to browse and steal files:
     * `ls` or `dir` → List files and folders in the current directory.
     * `cd <folder>` → Move into a folder.
     * `get <filename>` → Download a file from the target to your Kali machine.
     * `put <filename>` → Upload a file (like a reverse shell) from Kali to the target share.
     * `recurse ON` + `prompt OFF` + `mget *` → Download **all files and subfolders** at once.
     * `exit` → Close the SMB session.
     * 
