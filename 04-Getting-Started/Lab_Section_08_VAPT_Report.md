# 🛡️ VAPT Report — Section 8: Hardcoded Credentials & Hidden Admin Path Disclosure

**Target Host:** `<TARGET_IP>:<PORT>`  
**Vulnerability:** Information Disclosure (`robots.txt`) & Hardcoded Credentials in HTML Source Code  
**Severity:** High (CVSS: 7.5)  
**Status:** Open  

*(Note: Hidden directory names, login paths, credentials, and flag values are redacted to follow HTB rules.)*

---

## 1. Executive Summary
During the security test on the web application (`http://<TARGET_IP>:<PORT>`), a hidden administrative login page was revealed inside the public `robots.txt` file. Inspecting the HTML source code of that login page uncovered **hardcoded test credentials** left inside a developer comment. Using these credentials allowed unauthorized login and access to the target flag.

---

## 2. Technical Finding Details

* **Affected Service:** Web Application (HTTP)
* **Affected Files:** `/robots.txt` and `/[REDACTED].php`
* **Risk Level:** High
* **Root Cause:** Sensitive admin paths were listed in `robots.txt`, and plaintext test credentials were left inside client-side HTML comments in production.

---

## 3. Impact
Because the login path and credentials are exposed to anyone viewing the website, an attacker can:
* Quickly find hidden administrative or internal login pages.
* Log into the application without authorization using the hardcoded credentials.
* Access restricted features, sensitive data, or admin controls (including the target flag).

---

## 4. Proof of Concept (PoC)
Directory enumeration on the target web application discovered standard files including `robots.txt`. Checking `robots.txt` revealed a disallowed administrative login path (`/[REDACTED].php`). Opening the HTML source code (`view-source:`) of that login page exposed a hardcoded developer comment containing valid test credentials (`[REDACTED]:[REDACTED]`). Logging in through the web form with those credentials immediately granted access and revealed the target flag.

---

## 5. Remediation (How to Fix)
1. **Remove Hardcoded Credentials:** Never leave usernames, passwords, or test comments inside HTML, JavaScript, or any client-side code.
2. **Do Not Use `robots.txt` to Hide Admin Pages:** `robots.txt` is publicly readable and tells attackers where to look. Protect admin pages with real authentication, IP restrictions, or VPN access.
3. **Review Code Before Deployment:** Clean out all debug notes, test accounts, and temporary comments before pushing code to a live server.
