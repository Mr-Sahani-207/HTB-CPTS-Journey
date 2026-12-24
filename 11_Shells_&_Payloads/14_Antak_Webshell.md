# Antak Webshell

* **ippsec.rocks:** A free site to search hacking videos. It jumps directly to the exact video time for any topic (example: search `aspx` -> open `Cereal` video at `1:17:00`).
* **ASPX File:** A file used by Windows websites (ASP.NET). We upload `.aspx` shell to control a Windows server (just like `.php` is for Linux).
* **Antak Webshell:** A ready-made `.aspx` shell inside the **Nishang** toolset. It gives us a **PowerShell** box right inside the web browser.
* **File Path on Kali:** `/usr/share/nishang/Antak-WebShell/antak.aspx`
* **Copy Command:** `cp /usr/share/nishang/Antak-WebShell/antak.aspx /home/administrator/Upload.aspx`

## Important Steps Before Upload
* **Add Login (Line 14):** Change username and password inside the file so nobody else can use your shell.
* **Clean the File:** Delete extra comments and ASCII art. Antivirus (AV) often detects shells because of them.
* **Update Hosts File:** Add `<TARGET_IP> status.inlanefreight.local` to `/etc/hosts`.
* **Open Shell:** After uploading, go to `http://status.inlanefreight.local/files/upload.aspx` and log in.

## Good to Know
* **One Command at a Time:** Every command runs as a new process.
* **Built-in Buttons:** You can easily **Upload**, **Download**, **Encode & Execute** commands, and **Parse `web.config`** (to find hidden passwords).
