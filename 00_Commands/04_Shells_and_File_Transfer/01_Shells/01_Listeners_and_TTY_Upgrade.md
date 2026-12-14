# Shells: Netcat Listeners & TTY Upgrades

## Quick Placeholder Guide (Change these values for your lab)
* **`<PORT>`**: The port number matching your reverse shell payload (e.g., `4444`, `9443`, or `443`).

---

## 1. Start a Netcat Listener (Catch Incoming Reverse Shells)
**How to Use:** Run this command on your Kali machine **before** triggering any reverse shell payload so your terminal listens for and catches the incoming connection.

* **Kali (Start Listener on Standard Port):**
  ```bash
  nc -lvnp <PORT>
  ```
* **Kali (Start Listener on Privileged Port like 443 or 80):**
  ```bash
  sudo nc -lvnp 443
  ```
  * `-l`: Listen mode (wait for incoming connections).
  * `-v`: Verbose output (show connection details).
  * `-n`: Do not resolve DNS names (faster connection).
  * `-p <PORT>`: Specify the local port to listen on.

---

## 2. Upgrade Basic Shell to Interactive TTY Shell (Linux)
**How to Use:** Basic reverse shells (`/bin/sh`) lack a proper terminal (TTY), so commands like `su`, `sudo`, `nano`, arrow keys, and tab-completion fail (and `Ctrl + C` kills your entire shell). Run these steps inside your reverse shell to spawn and stabilize a full `/bin/bash` terminal.

* **Step 1 — Check Which Python Version is Installed (Target):**
  ```bash
  which python3 python
  ```
* **Step 2 — Spawn a Bash PTY (Target):**
  * Using Python 3 (Most Common):
    ```bash
    python3 -c 'import pty; pty.spawn("/bin/bash")'
    ```
  * Using Python 2 (Legacy Systems):
    ```bash
    python -c 'import pty; pty.spawn("/bin/bash")'
    ```
* **Step 3 — Stabilize TTY (Fix Arrow Keys, Tab-Complete & `Ctrl + C`):**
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
