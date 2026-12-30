## Meterpreter

### 1. What is Meterpreter?
* **Meterpreter** is a special, advanced shell inside Metasploit.
* Normal shells only run basic OS commands, but Meterpreter has many built-in hacking tools (like dumping passwords, stealing tokens, and migrating processes).
* That is why people call it the **"Swiss Army Knife"** of pentesting.

### 2. Three Main Features of Meterpreter
* **Stealthy (Hidden):**
  * It runs only in **RAM (memory)** and writes **no files** to the hard disk.
  * It hides inside an existing running process using **DLL Injection** (no new process is created).
  * You can move it to another process using `migrate`.
  * All traffic between you and the target is **AES encrypted** (safe and hidden).
* **Powerful:**
  * It uses **channels**, so you can open a normal Windows/Linux OS shell or transfer files inside the same encrypted connection.
* **Extensible (Add More Tools Anytime):**
  * You can load new features and extensions over the network while it is running—no need to rebuild the payload.

### 3. How Meterpreter Starts (4 Simple Steps)
1. Target runs a small **stager** (reverse or bind connection).
2. Stager loads Meterpreter directly into memory (**Reflective DLL Injection**).
3. Meterpreter creates an **AES-encrypted** connection back to your Kali machine.
4. It automatically loads **`stdapi`** (basic commands) and **`priv`** (admin commands, if you have admin rights).

### 4. Complete Attack Flow (Low User to Full Control)
1. **Scan the Target:** Run `db_nmap` to find open ports and services (example: IIS 6.0 with WebDAV).
2. **Get Initial Shell:** Run a matching exploit to get **Meterpreter Session 1** (low-privilege user).
   * *Tip:* If the exploit uploads a file (like `.asp`) and fails to delete it, remember it leaves a trace that admins can catch.
3. **Check User & Steal Token:** If `getuid` gives *Access Denied*, list processes with `ps` and use `steal_token <PID>` to borrow a better user's permissions.
4. **Find Local Exploits:** Background the session (`bg`) and run `post/multi/recon/local_exploit_suggester` on it.
5. **Get `SYSTEM` (Privilege Escalation):** Pick a local exploit marked **"appears to be vulnerable"** (like `ms15_051_client_copy_image`), attach it to Session 1, and run it. You get **Session 2** as **`NT AUTHORITY\SYSTEM`** (full admin/root on Windows).
6. **Dump Passwords & Secrets:** As `SYSTEM`, run `hashdump`, `lsa_dump_sam`, and `lsa_dump_secrets`.

### 5. What Are Hashes & How Do We Use Them?
* Windows does not store normal passwords in its SAM database. It stores **NTLM Hashes** (a scrambled form of the password).
* Example line from `hashdump`:
  `Administrator:500:<LM_HASH>:<NTLM_HASH>:::`
  * `Administrator` = Username
  * `500
