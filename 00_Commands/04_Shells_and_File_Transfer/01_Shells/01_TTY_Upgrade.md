# Shells: Linux Interactive TTY Upgrades

**How to Use:** Basic reverse shells (`/bin/sh`) lack a proper terminal (TTY), so commands like `su`, `sudo`, `nano`, arrow keys, and tab-completion fail (and `Ctrl + C` kills your entire shell). Run these steps inside your reverse shell to spawn and stabilize a full `/bin/bash` terminal.

---

## Step 1 — Check Which Python Version is Installed (Target)
```bash
which python3 python
```

---

## Step 2 — Spawn a Bash PTY (Target)

* **Using Python 3 (Most Common):**
  ```bash
  python3 -c 'import pty; pty.spawn("/bin/bash")'
  ```

* **Using Python 2 (Legacy Systems):**
  ```bash
  python -c 'import pty; pty.spawn("/bin/bash")'
  ```

---

## Step 3 — Stabilize TTY (Fix Arrow Keys, Tab-Complete & `Ctrl + C`)

1. Press **`Ctrl + Z`** on your keyboard to send the reverse shell to the background.
2. Run this on your **Kali** terminal and press **Enter**:
   ```bash
   stty raw -echo; fg
   ```
3. Type **`reset`** and press **Enter** (if prompted for terminal type, enter `xterm` or `xterm-256color`).
4. Enable terminal colors and clear screen support (Target):
   ```bash
   export TERM=xterm-256color
   ```
