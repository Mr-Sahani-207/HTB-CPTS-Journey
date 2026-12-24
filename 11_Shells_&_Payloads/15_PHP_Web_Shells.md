# PHP Web Shells

## 1. What Is a PHP Web Shell?
* PHP runs on the server side and powers a very large number of websites (about 78.6% of websites whose server-side language is known, per W3Techs).
* If a website uses `.php` files (like `login.php`), we can try to upload a **PHP web shell** (`.php` file) to run system commands directly from the browser.

---

## 2. How to Upload a PHP Web Shell (rConfig 3.9.6 Case Study)
* **Target:** `rConfig 3.9.6` (login with default creds `admin:admin`).
* **Where to upload:** Go to **Devices > Vendors > Add Vendor** (Vendor Logo upload button).
* **Problem:** The website only allows image files (`.png`, `.jpg`, `.gif`) and blocks `.php` files.
* **Payload used:** WhiteWinterWolf's PHP Web Shell (saved as a `.php` file, e.g., `connect.php`). *(Tip: Remove author comments and links from the payload so defenders/AV do not spot it easily.)*

---

## 3. Bypassing File Upload Filter Using Burp Suite
1. Open **Burp Suite** and turn **Intercept ON**.
2. Set browser manual proxy to:
   * **HTTP Proxy:** `127.0.0.1`
   * **Port:** `8080`
3. Select your `.php` file (`connect.php`) in the Vendor Logo upload box and click **Save**.
4. In Burp Suite, forward requests until you see the **POST request** with your PHP file.
5. Change the `Content-Type` header to trick the server:
   * **From:** `Content-Type: application/x-php`
   * **To:** `Content-Type: image/gif`
6. Click **Forward** twice, then turn **Intercept OFF**.
7. Go back to the browser — you will see: `Added new vendor NetVen to Database` (broken image icon means it accepted the PHP file instead of a real image).

---

## 4. Using the Uploaded Web Shell
* Open the uploaded file path in your browser:
  ```text
  http://<TARGET_IP>/images/vendor/connect.php
  ```
* This opens a **non-interactive web shell** in your browser where you can run OS commands (like `whoami`, `sudo -l`).

---

## 5. Problems with Web Shells
* **Auto-delete:** Some websites automatically delete uploaded files after a short time.
* **Slow & unstable:** Browser shells are limited — moving through folders, uploading/downloading files, and running interactive commands is difficult.
* **Command chaining may fail:** Running two commands together (like `whoami && hostname`) often does not work.
* **Leaves proof behind:** The file stays on the server and can be found by defenders or used by other attackers.

---

## 6. Best Practices for Pentesters
* **Get a reverse shell quickly:** Use the web shell only to enter, then catch a stable reverse shell on your attack machine.
* **Delete the web shell:** Remove the uploaded `.php` file once you have a better shell so you do not leave an open backdoor.
* **Document everything for your report:** Always write down:
  * **File name** (e.g., `connect.php`)
  * **Upload location** (e.g., `/images/vendor/connect.php`)
  * **File hash** (**MD5** or **SHA1**) so the client's security team can verify it was your test file.

---

## Quick Rule to Remember
`PHP site` → `Upload blocked?` → **Burp Suite** (`Content-Type: image/gif`) → Open `/images/vendor/connect.php` → Catch reverse shell → Delete web shell & save hash.
