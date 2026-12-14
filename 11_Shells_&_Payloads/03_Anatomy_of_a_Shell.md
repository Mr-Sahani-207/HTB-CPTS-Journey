## Section 3: Anatomy of a Shell

### 1. How a Command-Line Interface (CLI) Works
Every CLI session is made up of **three main parts**:
1. **Operating System (OS):** The core system (Linux, Windows, or macOS).
2. **Terminal Emulator:** The window/app you open to type commands and read text output.
3. **Command Language Interpreter (The Shell):** The program inside that window that reads your commands and tells the OS what to do (e.g., `Bash`, `Zsh`, `cmd.exe`, `PowerShell`).

> **Key Takeaway:** A terminal emulator is just a window—it is not locked to one shell language. You can run `Bash`, `Zsh`, or even `PowerShell` inside the exact same terminal app.

---

### 2. Common Terminal Emulators by OS
| Terminal Emulator | Operating System |
| :--- | :--- |
| **Windows Terminal, cmder, PuTTY** | Windows |
| **xterm, GNOME Terminal, MATE Terminal, Konsole** | Linux |
| **Terminal, iTerm2** | macOS |
| **kitty, Alacritty** | Windows, Linux, and macOS |

---

### 3. Why Identifying the Shell Interpreter Matters in Pentesting
* Different shell languages understand different commands and syntax (for example, `Bash` supports `/dev/tcp` reverse shells, while basic `sh` does not; `PowerShell` understands cmdlets like `iwr`, while `cmd.exe` does not).
* Knowing which shell is running on a target machine tells you which payloads and scripts will actually work.

---

### 4. Quick Ways to Check Which Shell You Are Using (Linux)
* **Check the prompt symbol:** `$` usually means `Bash`, `sh`, or `Ksh`.
* **Check running processes (`ps`):**
  ```bash
  ps
  ```
* **Check environment variables (`env`) or current shell (`$0`):**
  ```bash
  env | grep SHELL
  echo $0
  ```

---

### 5. Quick Way to Check PowerShell Version & Edition
* **Check PowerShell version, edition, and host OS (`$PSVersionTable`):**
  ```powershell
  $PSVersionTable
  ```
  * **`PSEdition: Core`** $\rightarrow$ Cross-platform PowerShell 7+ (runs on Linux, macOS, and Windows).
  * **`PSEdition: Desktop`** $\rightarrow$ Classic Windows PowerShell 5.1 (built into Windows).
