## Remote Desktop Protocol (RDP) Connection (Kali to Windows)

> **Quick Placeholder Guide (Change these values for your lab):**
> - `<TARGET_IP>`: The target Windows machine's IP address (e.g., `10.129.201.55`).
> - `<USERNAME>`: Valid Windows username (e.g., `htb-student`).
> - `<PASSWORD>`: Valid Windows password kept inside single quotes `' '` so special characters do not break the command.

### Connect to Windows Desktop (`xfreerdp`)
**How to Use:** Run this command from your Kali terminal to open the remote Windows graphical desktop, skip SSL certificate warnings, keep keyboard shortcuts locked inside the remote window, and automatically resize the screen when you resize the window.

~~~bash
xfreerdp /v:<TARGET_IP> /u:<USERNAME> /p:'<PASSWORD>' /cert:ignore -grab-keyboard /dynamic-resolution
~~~
