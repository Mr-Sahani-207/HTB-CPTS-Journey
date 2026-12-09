# Linux File Transfer Methods — Lab Report

## 1. Lab Overview
* **Module:** File Transfers — Linux File Transfer Methods
* **Environment:** Attack Host (Kali / Pwnbox) & Target Linux Server
* **Goal:** Retrieve a file from the target web root over HTTP, and transfer a ZIP archive to the target machine using Base64 encoding, extract it with Python, and verify the extracted file hash.

---

## 2. Task 1: Retrieve `flag.txt` from Web Root

### Objective
Fetch and read `flag.txt` hosted on the target machine's web server from the attack host.

### Step-by-Step Execution
1. **Fetch the file and view HTTP response headers + content using `cURL` (`-i` includes headers):**
   ```bash
   curl -i http://10.129.10.25/flag.txt
   ```
2. **Alternative Method (Download/Read using Python 3 `urllib.request`):**
   ```bash
   python3 -c 'import urllib.request; print(urllib.request.urlopen("http://10.129.10.25/flag.txt").read().decode())'
   ```
3. **Result:** Successfully retrieved and read the contents of `flag.txt` over HTTP.

---

## 3. Task 2: Transfer `upload_nix.zip` via Base64, Extract with Python, and Verify Hash

### Objective
Transfer `upload_nix.zip` from the attack host to the target Linux machine using Base64 encoding/decoding, extract the archive using Python's `zipfile` module (without `unzip`), and run `hasher` on the extracted file.

### Step-by-Step Execution
1. **Check MD5 hash and encode `upload_nix.zip` to single-line Base64 on Attack Host:**
   ```bash
   md5sum upload_nix.zip
   cat upload_nix.zip | base64 -w 0; echo
   ```
2. **Connect to the target Linux machine via SSH:**
   ```bash
   ssh target_user@10.129.10.25
   ```
3. **Decode the Base64 string back into `upload_nix.zip` and verify MD5 hash on Target:**
   ```bash
   echo -n '<BASE64_STRING>' | base64 -d > upload_nix.zip
   md5sum upload_nix.zip
   ```
4. **Extract the ZIP archive using Python's built-in `zipfile` module:**
   ```bash
   python3 -m zipfile -e upload_nix.zip .
   ls -la
   ```
5. **Run `hasher` on the extracted file:**
   ```bash
   hasher <EXTRACTED_FILE_NAME>
   ```
6. **Result:** The archive transferred cleanly via Base64 with matching MD5 hashes, extracted without needing `unzip`, and passed verification using `hasher`.
