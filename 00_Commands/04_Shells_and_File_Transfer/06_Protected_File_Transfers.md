## Protected File Transfers — Commands & Tools Cheatsheet (Windows & Linux)

### Quick Placeholder Guide

* `<SCRIPT_PATH>`: Path to the `Invoke-AESEncryption.ps1` script on Windows (e.g., `.\Invoke-AESEncryption.ps1`).
* `<SECRET_KEY>`: Strong password/key used for encryption and decryption (e.g., `p4ssw0rd`).
* `<INPUT_FILE>`: Path to the plain file you want to encrypt (e.g., `.\scan-results.txt` or `/etc/passwd`).
* `<ENCRYPTED_FILE>`: Path to the encrypted file (e.g., `.\scan-results.txt.aes` or `passwd.enc`).
* `<DECRYPTED_FILE>`: Output path for the restored plain file (e.g., `passwd`).
* `<PLAIN_TEXT>`: Raw text string to encrypt on Windows (e.g., `"Secret Text"`).
* `<BASE64_CIPHER>`: Base64-encoded ciphertext string to decrypt on Windows (e.g., `"LtxcRelxrDLrDB9rBD6JrfX/czKjZ2CUJkrg++kAMfs="`).

---

### 1. Windows File & String Encryption (`Invoke-AESEncryption.ps1`) — Windows Only

* **Use Case:** Encrypt sensitive files or strings using AES-256 on a Windows target before exfiltrating them over unencrypted protocols (HTTP, Netcat, etc.).

#### A. Import the `Invoke-AESEncryption.ps1` Script

**Template:**

```powershell
Import-Module <SCRIPT_PATH>
```

**Example:**

```powershell
Import-Module .\Invoke-AESEncryption.ps1
```

#### B. Encrypt a File on Windows (Creates `.aes` Output)

**Template:**

```powershell
Invoke-AESEncryption -Mode Encrypt -Key "<SECRET_KEY>" -Path <INPUT_FILE>
```

**Example:**

```powershell
Invoke-AESEncryption -Mode Encrypt -Key "p4ssw0rd" -Path .\scan-results.txt
```

#### C. Decrypt an `.aes` File on Windows

**Template:**

```powershell
Invoke-AESEncryption -Mode Decrypt -Key "<SECRET_KEY>" -Path <ENCRYPTED_FILE>
```

**Example:**

```powershell
Invoke-AESEncryption -Mode Decrypt -Key "p4ssw0rd" -Path .\scan-results.txt.aes
```

#### D. Encrypt a Plain Text String (Outputs Base64)

**Template:**

```powershell
Invoke-AESEncryption -Mode Encrypt -Key "<SECRET_KEY>" -Text "<PLAIN_TEXT>"
```

**Example:**

```powershell
Invoke-AESEncryption -Mode Encrypt -Key "p@ssw0rd" -Text "Secret Text"
```

#### E. Decrypt a Base64 Cipher String

**Template:**

```powershell
Invoke-AESEncryption -Mode Decrypt -Key "<SECRET_KEY>" -Text "<BASE64_CIPHER>"
```

**Example:**

```powershell
Invoke-AESEncryption -Mode Decrypt -Key "p@ssw0rd" -Text "LtxcRelxrDLrDB9rBD6JrfX/czKjZ2CUJkrg++kAMfs="
```

---

### 2. Linux File Encryption & Decryption (`openssl`) — Linux Only

* **Use Case:** Encrypt sensitive files on a Linux target using AES-256 with PBKDF2 (`100,000` iterations) prior to file transfer, and decrypt them safely back on your attack machine.

#### A. Encrypt a File using OpenSSL

**Template:**

```bash
openssl enc -aes256 -iter 100000 -pbkdf2 -in <INPUT_FILE> -out <ENCRYPTED_FILE>
```

**Example:**

```bash
openssl enc -aes256 -iter 100000 -pbkdf2 -in /etc/passwd -out passwd.enc
```

#### B. Decrypt a File using OpenSSL

**Template:**

```bash
openssl enc -d -aes256 -iter 100000 -pbkdf2 -in <ENCRYPTED_FILE> -out <DECRYPTED_FILE>
```

**Example:**

```bash
openssl enc -d -aes256 -iter 100000 -pbkdf2 -in passwd.enc -out passwd
```
