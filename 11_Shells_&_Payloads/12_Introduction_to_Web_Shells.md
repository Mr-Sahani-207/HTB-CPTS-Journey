# Introduction to Web Shells

## 1. Why Web Apps Matter in Pentesting
* Today, most companies move their services online (websites and web apps).
* In **external pentests**, companies usually keep their outer network very secure (services like **SMB** are closed from the outside).
* Because of this, **getting inside (initial foothold)** usually happens through:
  1. **Web Application Attacks** (File upload, SQL injection, RFI/LFI, Command injection)
  2. **Password Spraying** (Trying common passwords on VPN, OWA, Citrix, RDS portals)
  3. **Social Engineering**

---

## 2. What is a Web Shell?
* A **web shell** is a **browser-based shell**.
* It lets you run OS commands on the target web server straight from your web browser.
* To get a web shell, you first need a way to **upload a file** written in a web language (like **PHP**, **JSP**, or **ASP.NET**).

---

## 3. Common Ways to Upload a Web Shell
| Method | Simple Explanation |
| :--- | :--- |
| **File Upload Forms** | Public upload forms or user profile picture uploads (after bypassing client-side checks). |
| **App Deployment (WAR files)** | Platforms like **Tomcat**, **Axis2**, or **WebLogic** let you upload JSP code inside a `.war` file. |
| **Misconfigured FTP** | An FTP server that allows you to upload files directly into the website's `webroot` folder. |

---

## 4. Important Warning (Do Not Rely Only on Web Shells)
* Web shells can be **unstable** and **unreliable**.
* Some web apps **automatically delete** uploaded files after some time.
* **Best Practice:** Use a web shell first to get **Remote Code Execution (RCE)**, then quickly upgrade it to a proper **interactive reverse shell**.

---

## Quick Rule to Remember
**Find Upload Bug → Upload PHP/JSP/ASP.NET File → Run Commands in Browser → Upgrade to Reverse Shell**
