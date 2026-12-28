## Sessions & Jobs 

### 1. What Are Sessions?
* When you successfully exploit a target machine, Metasploit opens a live connection (shell or Meterpreter) to that target—this is called a **Session**.
* `msfconsole` can handle multiple sessions at the same time.
* You can **background** a session (`Ctrl + Z` or `background`) to return to `msf6 >` without closing your connection to the target.
* While a session is in the background, you can run **Post-Exploitation (`post`) modules** (like credential gatherers, local exploit suggesters, or internal network scanners) on it by setting `SESSION <ID>`.

### 2. What Are Jobs?
* **Jobs** are tasks (like exploits or listeners such as `multi/handler`) that run in the **background** inside `msfconsole`.
* Running an exploit with `-j` (`exploit -j`) turns it into a background job so your console stays free for other commands.
* If a background listener is holding a port (like `4444`), pressing `Ctrl + C` will **not** free that port. You must use `jobs` to list and kill the job properly.

### 3. Quick Difference: Sessions vs. Jobs
* **Session** = Active shell/connection to a compromised target machine.
* **Job** = Background task or listener running inside `msfconsole`.
