## Protected File Transfers (Encrypting Sensitive Data in Transit)

### 1. Why Encrypt Files Before Transfer?

* **Protecting Sensitive Assessment Data:** Penetration testers frequently handle sensitive artifacts such as user lists, password hashes (`NTDS.dit`), and Active Directory enumeration data.
* **Fallback When Encrypted Channels Are Unavailable:** While encrypted transport protocols like **SSH**, **SFTP**, and **HTTPS** are preferred, restrictive environments often force us to use unencrypted channels (such as plain HTTP or Netcat). Encrypting files beforehand prevents unauthorized third parties from reading intercepted data in transit.
* **Operational Ethics & DLP Testing:** Unless explicitly authorized by the client, never exfiltrate real Personally Identifiable Information (PII), financial records, or trade secrets. When testing Data Loss Prevention (DLP) or egress filtering controls, create dummy files that mimic sensitive formats instead.

---

### 2. File Encryption on Windows (`Invoke-AESEncryption.ps1`)

* **Overview & Use Case:**
  * `Invoke-AESEncryption.ps1` is a lightweight PowerShell script that performs **AES-256 (CBC mode)** encryption and decryption on both files and text strings.
  * When encrypting a file, it automatically appends the `.aes` extension (e.g., `scan-results.txt` becomes `scan-results.txt.aes`) and preserves the original file's `LastWriteTime` timestamp.
  * Always use a strong, unique encryption key per client engagement.

* **Working Examples (Windows PowerShell):**

  **Import the PowerShell Script:**

  ```powershell
  Import-Module .\Invoke-AESEncryption.ps1
  ```

  **Encrypt a File:**

  ```powershell
  Invoke-AESEncryption -Mode Encrypt -Key "p4ssw0rd" -Path .\scan-results.txt
  ```

  **Decrypt a File:**

  ```powershell
  Invoke-AESEncryption -Mode Decrypt -Key "p4ssw0rd" -Path .\scan-results.txt.aes
  ```

  **Encrypt a Text String (Outputs Base64):**

  ```powershell
  Invoke-AESEncryption -Mode Encrypt -Key "p@ssw0rd" -Text "Secret Text"
  ```

  **Decrypt a Base64 String:**

  ```powershell
  Invoke-AESEncryption -Mode Decrypt -Key "p@ssw0rd" -Text "LtxcRelxrDLrDB9rBD6JrfX/czKjZ2CUJkrg++kAMfs="
  ```

---

### 3. File Encryption on Linux (`openssl`)

* **Overview & Use Case:**
  * `openssl` is pre-installed on most Linux distributions and can encrypt sensitive files locally before transferring them over raw TCP/HTTP channels.
  * **Key Flags:**
    * `-aes256`: Specifies the AES-256-CBC encryption cipher.
    * `-pbkdf2`: Uses Password-Based Key Derivation Function 2 to protect against brute-force attacks.
    * `-iter 100000`: Sets the key derivation iteration count to `100,000` for stronger resistance against password cracking.
    * `-d`: Decrypts an encrypted file.

* **Working Examples (Linux Bash):**

  **Encrypt `/etc/passwd`:**

  ```bash
  openssl enc -aes256 -iter 100000 -pbkdf2 -in /etc/passwd -out passwd.enc
  ```

  **Decrypt `passwd.enc`:**

  ```bash
  openssl enc -d -aes256 -iter 100000 -pbkdf2 -in passwd.enc -out passwd
  ```
