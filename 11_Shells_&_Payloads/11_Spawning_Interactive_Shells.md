# Spawning Interactive Shells (Easy Notes)

When we get a basic shell on a Linux target, it is often limited (no prompt, `su` or `sudo` does not work). This is called a **limited / jail shell** or **non-tty shell**.

If **Python** is not installed on the target, we can use other tools to get a proper **interactive shell**.

---

## 1. Methods to Spawn an Interactive Shell

> Note: You can replace `/bin/sh` with `/bin/bash` if bash is available.

| Tool / Language | Command | Simple Note |
| :--- | :--- | :--- |
| **Shell (`sh`)** | `/bin/sh -i` | Easiest way. Starts shell in interactive mode (`-i`). |
| **Perl** | `perl -e 'exec "/bin/sh";'` | Runs from terminal if Perl is installed. |
| **Perl (script)** | `perl: exec "/bin/sh";` | Used inside a script. |
| **Ruby** | `ruby: exec "/bin/sh"` | Used inside a script. |
| **Lua** | `lua: os.execute('/bin/sh')` | Used inside a script. |
| **AWK** | `awk 'BEGIN {system("/bin/sh")}'` | Built into almost every Linux system. |
| **Find (with awk)** | `find / -name nameoffile -exec /bin/awk 'BEGIN {system("/bin/sh")}' \;` | Searches for a file, then runs awk to open a shell. |
| **Find (direct)** | `find . -exec /bin/sh \; -quit` | Directly opens a shell using `-exec` (if a file is found). |
| **Vim (one-liner)** | `vim -c ':!/bin/sh'` | Opens Vim and runs a shell command right away. |
| **Vim (inside editor)** | `:set shell=/bin/sh` then `:shell` | Type these two lines inside Vim to escape to a shell. |

---

## 2. Check Permissions After Getting a Shell

Once you have a stable interactive shell, check what your user is allowed to do:

### Check File / Binary Permissions
```bash
ls -la <path/to/fileorbinary>
```
Shows who owns the file and if you can **read, write, or execute** it.

### Check Sudo Permissions
```bash
sudo -l
```
Shows what commands your current user can run as **root** (super user).

* Example output:
  ```text
  (ALL : ALL) NOPASSWD: ALL
  ```
* **Meaning:** Your user can run **any command as root without a password**.

---

## Quick Rule to Remember
1. Limited shell + no Python -> try **`/bin/sh -i`**, **`perl`**, **`awk`**, **`find`**, or **`vim`**.
2. Once interactive -> run **`ls -la`** and **`sudo -l`** to find a way to become **root**.
