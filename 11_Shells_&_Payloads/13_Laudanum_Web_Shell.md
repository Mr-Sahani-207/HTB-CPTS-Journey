# Laudanum Web Shell

## 1. What is Laudanum?
* A ready-made collection of **web shells** built into **Kali Linux** and **Parrot OS**.
* Location: `/usr/share/laudanum`
* Includes shells for: **ASP, ASPX, JSP, PHP**, etc.

## 2. Basic Steps to Use Laudanum
1. **Add Target to `/etc/hosts`:**
   `<target-ip> status.inlanefreight.local`
2. **Copy the Shell (Never edit the original):**
   `cp /usr/share/laudanum/aspx/shell.aspx /home/kali/demo.aspx`
3. **Edit the File:**
   * Add your **Kali `tun0` IP** in the `allowedIps` line (around line 59) so only you can use the shell.
   * **Tip:** Remove comments and ASCII art to avoid Antivirus/defender alerts.
4. **Upload & Open in Browser:**
   * Upload `demo.aspx` using the website's upload feature.
   * Visit the uploaded path: `http://status.inlanefreight.local/files/demo.aspx`
   * Run commands (like `whoami`, `systeminfo`) in the `cmd /c` box.

## 3. Remember
* Always use `allowedIps` so nobody else hijacks your web shell.
* Upload paths are not always shown—sometimes filenames are randomized.
* Web shells are best used to get initial **RCE**, then upgraded to a **reverse shell**.
