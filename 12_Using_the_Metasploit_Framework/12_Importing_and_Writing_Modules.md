# Metasploit: Importing and Writing Modules (Notes)

> **One-line idea:** If `msfconsole` does not have the exploit you need, download the `.rb` file, put it in the right folder with a clean name, and reload. If you want to make a new module, copy a similar one and edit it.

---

## Part 1: Importing a Ready-Made Module

### Why do we import manually?
Normally, updating Metasploit gives you new modules from the main GitHub branch. Manual import is useful when you need **only one exploit** and do not want to update everything.

### Where to find Metasploit modules
* **Website:** Exploit-DB has a special **Metasploit Framework (MSF)** tag (`https://www.exploit-db.com/?tag=3`). It shows exploits already made for Metasploit.
* **Terminal:** You can also search offline Exploit-DB with `searchsploit`.
* **Important catch:** Metasploit modules end in `.rb` (Ruby). Still, **not every `.rb` file is a Metasploit module**. Some are just normal Ruby scripts.

### The 2 folders where Metasploit keeps modules
* **Main system folder:** `/usr/share/metasploit-framework/modules/`
* **Your hidden user folder:** `~/.msf4/modules/`
  * Sometimes `~/.msf4/modules/` does not have all subfolders inside it.
  * You need to make the same subfolder structure there so `msfconsole` can find your file.

### File naming rule (very important)
Use **`snake_case`** for module file names:
* Small (lowercase) letters only
* Numbers allowed
* Underscores (`_`) instead of dashes (`-`)

Using dashes (`-`) or wrong names can cause loading errors.
* **Right:** `nagios3_command_injection.rb`
* **Wrong:** `nagios3-command-injection.rb`

### Small trick: plural vs singular
* On your computer disk, the folder name is **plural**: `modules/exploits/...`
* Inside `msfconsole`, the `use` command uses **singular**: `use exploit/...`

### How loading works
After copying a `.rb` file into the folder, `msfconsole` needs to refresh so it can see the new module. You can either start `msfconsole` with the modules folder path, load the path while inside `msfconsole`, or simply reload all modules.

---

## Part 2: Writing or Porting a Module (Easy Overview)

* Metasploit modules are written in **Ruby**.
* They use **hard tabs** (pressing the Tab key), not spaces.
* Do **not** write code from zero. Pick a working module from the same category folder, copy it as a base (**boilerplate**), and change it for your exploit.

### The 4 parts inside a Metasploit module

#### 1. `include` (Mixins = ready helper tools)
You put `include` lines at the top to reuse built-in Metasploit features:

| Mixin | Simple Meaning |
| :--- | :--- |
| `Msf::Exploit::Remote::HttpClient` | Helps send HTTP requests to a website |
| `Msf::Exploit::PhpEXE` | Makes a first-stage PHP payload |
| `Msf::Exploit::FileDropper` | Uploads files and cleans them up after getting a session *(remove if not needed)* |
| `Msf::Auxiliary::Report` | Saves data into the Metasploit database |

#### 2. `initialize` (Module ID card)
Stores basic details about the exploit:
* **Name & Description:** What the exploit is and what it does
* **License:** Usually `MSF_LICENSE`
* **Author:** Who found the bug and who made the module
* **References:** CVE number, links, and patch info
* **Platform & Arch:** What system it targets (for example: `php` and `ARCH_PHP`)
* **Notes:** Side effects (like logs), stability, and reliability
* **Targets, Privileged, DisclosureDate, DefaultTarget:** Extra version and date info

#### 3. `register_options` (Settings for `show options`)
Defines what the user fills in using `set`:
* **`OptString`:** For normal text (like a URL path or username)
* **`OptPath`:** For a file path (like a password wordlist file)

Example of a wordlist option in Ruby:
```ruby
OptPath.new('PASSWORDS', [ true, 'The list of passwords',
  File.join(Msf::Config.data_directory, "wordlists", "passwords.txt") ])
```

#### 4. Exploit code (The actual attack)
HTB shows the **Bludit 3.9.2 (`CVE-2019-17240`)** bypass as an example:
* The site blocks an IP after 10 wrong login tries.
* The site trusts the `X-Forwarded-For` and `Client-IP` HTTP headers to check who you are.
* The script sends a new fake `X-Forwarded-For` header and a fresh `tokenCSRF` on every password try to avoid the block.

> **Heads-up:** The Bludit code at the end of HTB Section 12 is only a **rough example**, not a finished working module. It pastes normal Ruby `HTTPClient` code into the module template instead of using Metasploit's own HTTP methods.

---

## Quick Fix Table

| Problem | Likely Reason | Easy Fix |
| :--- | :--- | :--- |
| New module not in `search` | `msfconsole` did not refresh yet | Reload modules or double-check the folder path |
| Error loading the `.rb` file | Bad file name (dashes or capitals) | Rename using `snake_case` (small letters, numbers, `_`) |
| `.rb` file still will not load | It is a normal Ruby script, not an MSF module | Check if the file has `class MetasploitModule < Msf::Exploit` |
| Error when running `use` | Used plural `exploits/` instead of singular | Change it to `use exploit/...` |
