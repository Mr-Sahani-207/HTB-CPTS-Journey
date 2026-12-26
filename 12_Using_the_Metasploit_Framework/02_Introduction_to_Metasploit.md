# Using the Metasploit Framework — Section 2: Introduction to Metasploit

## 1. What is Metasploit?
* A **Ruby-based**, modular penetration testing platform.
* Used to **write, test, and run exploit code**.
* Comes with ready-made, tested exploits for common unpatched bugs.
* Think of it as a **Swiss Army knife** for pentesters—not magic, just a powerful set of tools in one place.
* **How it works:** Pick an **exploit** (to break in) + pick a **payload** (to get a shell/access).

---

## 2. Two Versions of Metasploit

| Feature | Metasploit Framework (Free) | Metasploit Pro (Paid) |
| :--- | :--- | :--- |
| **Type** | Open-source, community-driven | Commercial, enterprise-focused |
| **Interface** | Command-line (`msfconsole`) | Web GUI + Pro console |
| **Extra Features** | Core modules and tools | Task chains, Quick Start Wizards, Social Engineering/Phishing, Nexpose integration, auto-reporting |

---

## 3. What is `msfconsole`?
* The main, most popular, and most stable **command-line interface** for Metasploit Framework.
* Gives access to almost all features in one place.
* Supports **tab-completion**, command history, and running normal Linux commands inside it.
* Manages multiple targets using **sessions** and **jobs** (like tabs in a web browser).

---

## 4. Folder Structure (Architecture)
By default, all base files are stored in: `/usr/share/metasploit-framework/`

* **`data/`, `documentation/`, `lib/`** — Core working files of `msfconsole` and technical docs.
* **`modules/`** — Ready-made attack code, split into **7 folders**:
  * `auxiliary` — Scanners, fuzzers, and helper modules (no shell).
  * `encoders` — Change how a payload looks.
  * `evasion` — Help payloads avoid antivirus/defenses.
  * `exploits` — Code that takes advantage of a vulnerability.
  * `nops` — Padding bytes used in buffer overflow attacks.
  * `payloads` — The code that gives you access/a shell after an exploit succeeds.
  * `post` — Post-exploitation modules (used *after* getting inside).
* **`plugins/`** — Extra add-ons (`.rb` files like `sqlmap.rb`, `nessus.rb`, `auto_add_route.rb`) for automation.
* **`scripts/`** — Meterpreter and helper scripts (`meterpreter`, `ps`, `resource`, `shell`).
* **`tools/`** — Standalone CLI tools (`exploit`, `payloads`, `password`, `recon`, etc.) you can run directly from `msfconsole`.

---

## Key Takeaway
Knowing Metasploit's folder layout helps you understand how the tool works under the hood and makes it easy to import or write your own modules later.
