## Databases

### 1. Why Use Databases in Metasploit?
* When testing multiple machines or big networks, scan results, open ports, and passwords get messy and hard to track in the terminal.
* `msfconsole` has built-in support for **PostgreSQL** to automatically store and organize all your findings in one place.
* Saved data stays safe on your disk even after you close `msfconsole` or restart your VM.

---

### 2. Setting Up & Connecting the Database
* **PostgreSQL** must be running on Kali before Metasploit can use the database (`sudo systemctl start postgresql`).
* `sudo msfdb init` creates the database user (`msf`), databases, and config file.
* `sudo msfdb run` starts `msfconsole` already connected to PostgreSQL.
* `db_status` confirms the connection (`Connected to msf. Connection type: postgresql.`).

---

### 3. Workspaces (Project Folders)
* **Workspaces** work like folders in a project.
* They keep the data (IPs, ports, credentials, loot) of one target machine completely separate from other targets.
* The default workspace is named `default`. The `*` symbol shows which workspace is currently active.
* You can create (`-a`), switch (`workspace <name>`), rename (`-r`), and delete (`-d`) workspaces.

---

### 4. Importing, Scanning & Backing Up Data
* **Import (`db_import`):** Bring an existing Nmap scan (`.xml` format is preferred) into your active workspace so you don't have to scan again.
* **Scan Inside MSF (`db_nmap`):** Run Nmap directly inside `msfconsole`. All discovered hosts and open ports are saved automatically to the database.
* **Backup (`db_export`):** Export your entire workspace as an `.xml` (or `pwdump`) file so you can restore it later if anything goes wrong.

---

### 5. Managing Saved Data (4 Core Tables)
* **`hosts`:** Stores all discovered target IP addresses, hostnames, and OS details. You can also add, delete, or filter columns.
* **`services`:** Stores all open ports, protocols, and running services. Using the `-R` flag (example: `services -p 445 -R`) automatically sets `RHOSTS` in your active exploit module.
* **`creds`:** Stores all gathered usernames, passwords, NTLM hashes, and SSH keys. You can add them manually or filter by service (`-s`).
* **`loot`:** Stores dumped sensitive files collected from targets, such as password hashes, `passwd`/`shadow` files, and screenshots.

---

### One-Line Summary
The Metasploit database acts like a **smart notebook** powered by PostgreSQL—it organizes your scans into separate folders (`workspace`), saves results automatically (`db_nmap`/`db_import`), and lets you quickly pull IPs, ports, passwords, and files (`hosts`, `services`, `creds`, `loot`) whenever you need them.
