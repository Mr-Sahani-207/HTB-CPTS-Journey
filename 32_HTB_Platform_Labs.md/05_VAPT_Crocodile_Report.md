# VAPT Report — HTB Crocodile

## 1. Basic Info
* **Target:** Crocodile (Hack The Box — Starting Point Tier 1)
* **Test Type:** Black-Box Penetration Test
* **Tester:** Satish Sahani (`Satish5298`)
* **Date:** December 27, 2026
* **Result:** Completed (Flag Found)[cite: 1]

---

## 2. Short Summary
I tested the **Crocodile** machine to find security mistakes. I found **two main problems**:
1. The **FTP server** allowed anyone to log in without a password (`anonymous`) and download files containing usernames and passwords.
2. The **website** had a hidden admin login page (`login.php`) that accepted those leaked passwords.

By using those passwords, I logged in as admin and got the flag.

### Risk Table
| Risk Level | Issue |
| :--- | :--- |
| **Critical** | Anonymous FTP login leaking usernames & passwords |
| **High** | Admin login page accepting leaked plain-text passwords |
| **Medium** | Servers showing their exact software versions |

---

## 3. Tools & Steps Used
* **Tools:** `Nmap`, `ftp`, `gobuster` (or `dirb`), Web Browser
* **Steps:**
  1. Scanned open ports with `Nmap` (found FTP on port `21` and HTTP on port `80`).
  2. Logged into FTP with `anonymous` and downloaded password files.
  3. Found the hidden `login.php` page on the website.
  4. Logged in using the leaked credentials and captured the flag.

---

## 4. Findings & How to Fix Them

### Finding 1: Anonymous FTP & Leaked Passwords
* **Risk:** Critical
* **Port:** `21` (FTP)
* **What happened:** Anyone could log into the FTP server using the username `anonymous` with no password. Inside, there were two files (`allowed.userlist` and `allowed.userlist.passwd`) with real usernames and passwords in plain text.
* **Danger:** Any attacker can steal these passwords and use them to log into other accounts.
* **How to reproduce (PoC):**
  ```bash
  ftp <target_IP>
  # Username: anonymous
  # Password: (press Enter)
  ls
  get allowed.userlist
  get allowed.userlist.passwd
  ```
* **How to fix:**
  * Turn off anonymous FTP login (`anonymous_enable=NO` in `vsftpd.conf`).
  * Never keep password files on public FTP folders.
  * Use **SFTP** or **FTPS** instead of plain FTP.

---

### Finding 2: Exposed Admin Login Page
* **Risk:** High
* **Port:** `80` (HTTP)
* **What happened:** Scanning the website folders showed an admin login page at `http://<target_IP>/login.php`. The passwords stolen from FTP worked directly on this page and opened the admin dashboard with the flag.
* **Danger:** Attackers can take over the admin panel and read or change sensitive data.
* **How to reproduce (PoC):**
  1. Open `http://<target_IP>/login.php` in a browser.
  2. Enter the username and password found in the FTP files.
  3. Access the admin dashboard and copy the flag.
* **How to fix:**
  * Turn on **Two-Factor Authentication (2FA / MFA)** for admin logins.
  * Store passwords as secure hashes (like **bcrypt**), not plain text.
  * Allow only trusted IPs or VPN users to open admin pages.

---

### Finding 3: Version Info Showing Publicly
* **Risk:** Medium
* **Ports:** `21` (FTP) and `80` (HTTP)
* **What happened:** Both FTP and Apache web servers showed their exact software versions during scanning.
* **Danger:** Attackers can use version numbers to search for known exploits online.
* **How to fix:**
  * Hide version info in Apache (`ServerTokens Prod` and `ServerSignature Off`).
  * Change the FTP welcome banner so it does not show the version.

---

## 5. Final Conclusion
The **Crocodile** machine was easy to break into because anonymous FTP was left open and password files were stored inside it. Turning off anonymous FTP, deleting plain-text password files, and adding 2FA to the admin login page will fix these issues.
