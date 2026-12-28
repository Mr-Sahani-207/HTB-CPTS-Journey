## Plugins

### 1. What Are Plugins?
* **Plugins** are third-party tools or extra add-ons (`.rb` Ruby files) that integrate directly into `msfconsole`.
* Instead of switching between different tools and importing/exporting results manually, plugins add new commands inside `msfconsole` and automatically save results into your Metasploit database.

### 2. Where Are Plugins Stored?
* All default and custom plugins live in one folder on Kali Linux:
  `/usr/share/metasploit-framework/plugins/`

### 3. Installing Custom Plugins
* If a plugin is not pre-installed (like DarkOperator's `pentest.rb`), download its `.rb` file from GitHub and copy it into `/usr/share/metasploit-framework/plugins/`.
* Then launch `msfconsole` and load it using the `load` command.

### 4. What About Mixins?
* Metasploit is written in Ruby, and **Mixins** are a Ruby programming feature used to share/reuse code across modules using `include`.
* **Note:** Beginners do not need to worry about Mixins for pentesting or exams—it is only for advanced developers writing custom Metasploit code.
