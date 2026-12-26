# Targets

## 1. What is a Target?
* A **target** tells an exploit the exact **OS, service pack, or software version** of the victim machine.
* Different OS versions use different memory layouts. Choosing the right target helps the exploit hit the right memory address instead of crashing the system.
* **Simple comparison:**
  * **Exploit** = The key used to break in
  * **Payload** = The shell/access you get after breaking in
  * **Target** = Which exact OS/version you are unlocking

---

## 2. How to See & Select Targets
* First, select an exploit module with `use <no.>` — `show targets` will **not** work on the main `msf6 >` menu.
* **See available targets:**
  `show targets`
* **Select a target manually (by ID number):**
  `set target <id>`
  Example: `set target 6` *(never put an IP address here — IPs go in `RHOSTS`)*
* **Default option:** Most exploits default to `0 Automatic`, where Metasploit detects the target version on its own.

---

## 3. Always Check `info` First
Before running any new exploit module, run:
`info`

It shows you:
* What the vulnerability does and its CVE references
* All available target IDs
* Extra requirements (for example, needing a specific Java/JRE version)

---

## 4. Why Targets Vary (Return Addresses)
* Different OS versions, service packs, and language packs shift **return addresses** (like `jmp esp` or `pop/pop/ret`) in memory.
* In custom exploit development, finding the exact target requires:
  1. Getting a copy of the target binary file
  2. Using **`msfpescan`** to find the right return address

---

## Key Takeaway
Run **`info`** and **`show targets`** after selecting an exploit. Leave it on **`0 Automatic`** unless you know the exact OS/version or the automatic attempt fails.
