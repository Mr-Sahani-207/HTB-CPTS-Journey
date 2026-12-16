### Lab 1 — Web Service & Version Enumeration

**Objective:** Identify the web service running on a non-standard HTTP port (`8080`) using Nmap service version detection.

**Steps & Commands:**

* **Targeted Service Version Scan:**
  ```bash
  nmap -sV -p 8080 <TARGET_IP>
  ```
* **Finding:** Discovered port `8080/tcp` open and identified the running web server (`[REDACTED]`).
* **Takeaway:** Web servers often run on alternate ports like `8080` or `8443`; running targeted version scans (`-sV`) quickly identifies the web software for further enumeration.

---

### Lab 2 — Full TCP Port Enumeration

**Objective:** Identify a service running on a non-standard port by scanning all 65,535 TCP ports.

**Steps & Commands:**

* **Full Port & Service Scan:**
  ```bash
  nmap -sV -p- <TARGET_IP>
  ```
* **Finding:** Identified an open non-standard TCP port (`[REDACTED]/tcp`) running the target service.
* **Takeaway:** Default Nmap scans only check the top 1,000 common ports; running a full port scan (`-p-`) helps uncover services hidden on high or non-standard ports.

---

### Lab 3 — Authenticated SMB Share Enumeration & File Retrieval

**Objective:** Identify exposed SMB services via full-port scanning, log in using valid credentials, and retrieve sensitive files from restricted share folders.

**Steps & Commands:**

* **Full TCP Port Scan:**
  ```bash
  nmap -sV -p- <TARGET_IP>
  ```
  * **Finding:** Discovered port `445/tcp` (SMB) open on the target host.

* **SMB Share Listing:**
  ```bash
  smbclient -N -L //<TARGET_IP>
  ```
  * **Finding:** Listed available SMB shares and identified a restricted disk share (anonymous access denied).

* **Authenticated SMB Access & File Extraction:**
  ```bash
  smbclient -U <USERNAME> //<TARGET_IP>/<SHARE_NAME>
  ```
  * **Finding:** Logged in with provided credentials (password: `[REDACTED]`), checked internal user and restricted subdirectories (`cd <DIRECTORY>`), and downloaded sensitive files using `get` (`[REDACTED]`).

* **Takeaway:** Always check all accessible folders inside an SMB share after logging in—sensitive credentials and target files are often stored in separate user or restricted directories.
