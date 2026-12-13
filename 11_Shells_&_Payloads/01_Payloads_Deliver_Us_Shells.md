# Shells & Payloads — Module Notes

## Section 1: Shells Jack Us In, Payloads Deliver Us Shells

### 1. What is a Shell?
* A **shell** is a text-based terminal where you type commands to control a computer (like `Bash` or `Zsh` on Linux, and `cmd` or `PowerShell` on Windows).
* In hacking and pentesting, "popping a shell" or "catching a shell" simply means you found a weakness, used it, and got remote command-line control of the target machine.

### 2. Why Do We Need a Shell?
* **Full Control:** Without a shell, you can barely do anything on the target. Once you get a shell, you can check system files, become an admin (**Privilege Escalation**), jump to other computers on the network (**Pivoting**), and download or upload files (**File Transfers**).
* **Fast & Hard to Catch:** Using a text terminal (CLI) is much faster than using a full desktop screen (like RDP or VNC), and security tools are much less likely to notice you.

### 3. Three Ways We Look at a Shell
| Type | Simple Meaning |
| :--- | :--- |
| **Normal Computer Use** | The everyday terminal you use to run commands on your PC (`Bash`, `Zsh`, `cmd`, `PowerShell`). |
| **Hacking / Exploits** | Getting remote terminal access on a target machine after running an exploit (for example, using the EternalBlue exploit to get a Windows `cmd` prompt). |
| **Web Shell** | A small script file (like `shell.php`) uploaded to a website that lets you run system commands and read files right from your web browser. |

### 4. What is a Payload?
* **In Hacking:** A **payload** is the actual code you send to a target computer to take advantage of a weakness. Its main job is usually to give you a remote shell back on your own machine.
