### Section 8 — Web Enumeration & Source Code Disclosure

**Objective:** Enumerate hidden directories and files on the target web application, inspect exposed metadata and client-side source code for hardcoded credentials, and log in to retrieve the target flag.

**Steps & Commands:**

* **Directory & File Brute-Forcing:**
  ```bash
  gobuster dir -u http://<TARGET_IP>:<PORT> -w /usr/share/wordlists/dirb/common.txt
  ```
  * **Finding:** Discovered `/<DIRECTORY>`, `index.php`, and `robots.txt`.

* **robots.txt & Hidden Endpoint Discovery:**
  ```bash
  curl -s http://<TARGET_IP>:<PORT>/robots.txt
  ```
  * **Finding:** Identified a disallowed administrative login path (`/[REDACTED].php`).

* **HTML Source Code Review & Authentication:**
  * **Finding:** Checked the page source (`view-source:`) of the disallowed login page and found a hardcoded developer comment containing test credentials (`[REDACTED]:[REDACTED]`). Logged in through the web form using those credentials and retrieved the flag (`HTB{REDACTED}`).

* **Takeaway:** Always check `robots.txt` for disallowed paths and inspect client-side HTML source code (`view-source:`) on login pages—developers often leave sensitive paths and test credentials inside HTML comments.
