# Antak Webshell Cheatsheet

## Quick Placeholder Guide

* `<TARGET_IP>` : The target Windows machine's IP address (e.g., `10.129.45.12`).
* `<DOMAIN_NAME>` : The website domain name given in the lab (e.g., `status.inlanefreight.local`).
* `<FOLDER_PATH>` : Folder where you want to save the copied shell file (e.g., `.` for current folder or `/home/kali/Desktop`).
* `<NEW_NAME>` : Any custom file name without extension (e.g., `upload` or `status_check`).
* `<SHELL_USERNAME>` : Your custom username set on Line 14 of the shell (e.g., `htb-student`).
* `<SHELL_PASSWORD>` : Your custom password set on Line 14 of the shell (e.g., `ForLegitUseOnly` -> change to your own).
* `<UPLOAD_DIR>` : Folder on the target website where uploaded files are saved (e.g., `/files/`).

---

## Important Commands

### 1. Copy the Antak Webshell File
* **Use Case:** Copy the original `antak.aspx` file so you can edit the username and password safely without changing the main file.
* **Command:**
  ```bash
  cp /usr/share/nishang/Antak-WebShell/antak.aspx <FOLDER_PATH>/<NEW_NAME>.aspx
  ```
* **Example:**
  ```bash
  cp /usr/share/nishang/Antak-WebShell/antak.aspx ./upload.aspx
  ```

### 2. Edit Login Details (OPSEC)
* **Use Case:** Change the default username and password on **Line 14** so nobody else can use your shell. Also delete extra comments and ASCII art so Antivirus (AV) does not detect it easily.
* **Command:**
  ```bash
  nano <FOLDER_PATH>/<NEW_NAME>.aspx
  ```
* **Example:**
  ```bash
  nano ./upload.aspx
  ```

### 3. Add Target Website to `/etc/hosts`
* **Use Case:** Map the target IP to the lab domain name so the website opens in your browser.
* **Command:**
  ```bash
  echo "<TARGET_IP> <DOMAIN_NAME>" | sudo tee -a /etc/hosts
  ```
* **Example:**
  ```bash
  echo "10.129.45.12 status.inlanefreight.local" | sudo tee -a /etc/hosts
  ```

### 4. Open the Uploaded Shell in Browser
* **Use Case:** Access the Antak Webshell login page after uploading the file to the website.
* **URL:**
  ```text
  http://<DOMAIN_NAME><UPLOAD_DIR><NEW_NAME>.aspx
  ```
* **Example:**
  ```text
  [http://status.inlanefreight.local/files/upload.aspx](http://status.inlanefreight.local/files/upload.aspx)
  ```

---

## Quick Notes & Built-in Features

* **What it is:** Antak is a ready-made `.aspx` PowerShell webshell from the **Nishang** toolset for Windows/ASP.NET servers.
* **Every command is a new process:** If you run `cd C:\Users`, the next command will not stay inside `C:\Users`. Use full paths like `ls C:\Users`.
* **Built-in Buttons:** You can directly **Upload**, **Download**, **Encode & Execute** commands, and **Parse `web.config`** (to find hidden passwords).
