# Spawning Interactive Shells 

## Simple Placeholder Guide

* `<SHELL>` : Path to the shell you want to open (example: `/bin/sh` or `/bin/bash`).
* `<FILE_NAME>` : Any file name to search for (example: `test.txt` or `passwd`).
* `<FILE_PATH>` : Full path of a file or binary (example: `/usr/bin/python3`).

---

## 1. Interactive Shell with `/bin/sh`
* **Use Case:** Easiest way to start an interactive shell when you have a limited shell.
* **Command:**
  ```bash
  <SHELL> -i
  ```
* **Example:**
  ```bash
  /bin/sh -i
  ```

---

## 2. Spawn Shell with Perl
* **Use Case:** Open a shell if Perl is installed and Python is missing.
* **Command:**
  ```bash
  perl -e 'exec "<SHELL>";'
  ```
* **Example:**
  ```bash
  perl -e 'exec "/bin/sh";'
  ```

---

## 3. Spawn Shell with AWK
* **Use Case:** Open a shell using AWK (available on almost every Linux system).
* **Command:**
  ```bash
  awk 'BEGIN {system("<SHELL>")}'
  ```
* **Example:**
  ```bash
  awk 'BEGIN {system("/bin/sh")}'
  ```

---

## 4. Spawn Shell with `find` (Direct)
* **Use Case:** Directly launch a shell using the `find` command.
* **Command:**
  ```bash
  find . -exec <SHELL> \; -quit
  ```
* **Example:**
  ```bash
  find . -exec /bin/sh \; -quit
  ```

---

## 5. Spawn Shell with `find` + `awk`
* **Use Case:** Search for a file and then run `awk` to open a shell.
* **Command:**
  ```bash
  find / -name <FILE_NAME> -exec /bin/awk 'BEGIN {system("<SHELL>")}' \;
  ```
* **Example:**
  ```bash
  find / -name passwd -exec /bin/awk 'BEGIN {system("/bin/sh")}' \;
  ```

---

## 6. Spawn Shell with Vim (One-Liner)
* **Use Case:** Open Vim and launch a shell right away.
* **Command:**
  ```bash
  vim -c ':!<SHELL>'
  ```
* **Example:**
  ```bash
  vim -c ':!/bin/sh'
  ```

---

## 7. Escape Shell from Inside Vim
* **Use Case:** Open a shell when you are already stuck inside the Vim editor.
* **Command:**
  ```bash
  :set shell=<SHELL>
  :shell
  ```
* **Example:**
  ```bash
  :set shell=/bin/sh
  :shell
  ```

---

## 8. Script-Based One-Liners (Perl / Ruby / Lua)
* **Use Case:** Run these inside a script when you cannot use normal terminal commands.
* **Command:**
  ```bash
  perl: exec "<SHELL>";
  ruby: exec "<SHELL>"
  lua: os.execute('<SHELL>')
  ```
* **Example:**
  ```bash
  perl: exec "/bin/sh";
  ruby: exec "/bin/sh"
  lua: os.execute('/bin/sh')
  ```

---

## 9. Check File / Binary Permissions
* **Use Case:** See who owns a file or binary and if your user can read, write, or run it.
* **Command:**
  ```bash
  ls -la <FILE_PATH>
  ```
* **Example:**
  ```bash
  ls -la /usr/bin/find
  ```

---

## 10. Check Sudo Permissions (Privilege Escalation Step 1)
* **Use Case:** See which commands your current user can run as `root` (needs a stable interactive shell).
* **Command:**
  ```bash
  sudo -l
  ```
* **Example:**
  ```bash
  sudo -l
  # Look for output like: (ALL : ALL) NOPASSWD: ALL
  ```
