
# Shells: Netcat Listeners & TTY Upgrades

> **Quick Placeholder Guide (Change these values for your lab):**
> - `<PORT>`: The port number matching your reverse shell payload (e.g., `4444` or `9443`).

---

## 1. Start a Netcat Listener (Catch Incoming Reverse Shells)
**How to Use:** Run this command on your Kali machine before triggering any reverse shell payload so your terminal listens for and catches the incoming connection.

**Kali (Start Listener):**
~~~bash
nc -lvnp <PORT>
~~~
- `-l`: Listen mode (wait for incoming connections).
- `-v`: Verbose output (show connection details).
- `-n`: Do not resolve DNS names (faster connection).
- `-p <PORT>`: Specify the local port to listen on.

---

## 2. Upgrade Basic Shell to Interactive TTY Shell (Python)
**How to Use:** Basic reverse shells (`/bin/sh`) lack a proper terminal (TTY), so commands like `su`, `sudo`, `nano`, and tab-completion fail. Run one of these Python commands inside your reverse shell to spawn a fully interactive `/bin/bash` terminal.

**Target Linux (Using Python 3 — Most Common):**
~~~bash
python3 -c 'import pty; pty.spawn("/bin/bash")'
~~~

**Target Linux (Using Python 2 — Legacy Systems):**
~~~bash
python -c 'import pty; pty.spawn("/bin/bash")'
~~~

**Check Which Python Version is Installed:**
~~~bash
which python3 python
~~~
