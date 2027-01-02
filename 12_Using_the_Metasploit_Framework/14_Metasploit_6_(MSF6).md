# Metasploit 6 (MSF6) Updates — Easy Notes

> **Module:** Using the Metasploit Framework (Section 15)  
> **Topic:** August 2020 MSF6 Update — Key Points Only

---

## 1. Main Breaking Change (MSF5 vs MSF6)
- Updating to **MSF6** breaks old **MSF5** sessions — they stop working.
- Payloads made with **MSF5** will **not** connect to **MSF6** handlers.
- Both sides must use matching versions.

---

## 2. Better Encryption (Harder to Detect on Network)
- **AES Encryption:** All **5 Meterpreter types** now use end-to-end AES encryption between attacker and target:
  - Windows
  - Python
  - Java
  - Mettle
  - PHP
- **SMBv3 Support:** Added SMBv3 client and encryption support, making signature-based detection harder over SMB.

---

## 3. Cleaner Payloads (Less Text for Antivirus to Flag)
MSF6 removed clear text words that AV and IDS tools used to spot easily:

| What Changed | Old (MSF5) | New (MSF6) |
| :--- | :--- | :--- |
| Windows DLL functions | Found by **name** | Found by **ordinal (number)** |
| `ReflectiveLoader` export | Present as plain **text** | **Removed** as text data |
| Meterpreter commands | Sent as readable **strings** | Encoded as **integers (numbers)** |

---

## 4. Polymorphic Windows Shellcode
- Old shellcode looked the **same** every time (static).
- MSF6 adds a **randomization routine** that shuffles instructions around every time a payload is generated.
- It does the same job but looks different each time, helping improve evasion against common AV and IDS products.

---

## 5. Plugin Update: Mimikatz → Kiwi
- The old **`mimikatz`** Meterpreter extension was removed and replaced with **`kiwi`**.
- If you still try to load `mimikatz`, Metasploit automatically loads **`kiwi`** instead.

---

## 6. Quick Takeaway for Pentesting
- **Where Metasploit shines:** Tracking assessment data, post-exploitation, and **pivoting**.
- **Not mandatory:** Use Metasploit when it fits your workflow; manual tools work too.
- **Practice ideas:** Module-tagged HTB boxes, Academy targets, and **Dante Pro Lab** (great for pivoting).

---

## One-Line Revision (For Exams & Interviews)
- **MSF6 =** AES on all 5 Meterpreters + SMBv3 + ordinal DLL lookup + no `ReflectiveLoader` text + integer commands + randomized (polymorphic) shellcode + `kiwi` instead of `mimikatz`.
