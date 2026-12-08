# Hack The Box (HTB) — Redeemer Walkthrough

| Field | Details |
| :--- | :--- |
| **Machine Name** | Redeemer |
| **Platform** | Hack The Box (Starting Point — Tier 0) |
| **OS** | Linux |
| **Difficulty** | Very Easy |
| **Target Service** | `<REDACTED_SERVICE>` |
| **Vulnerability** | Unauthenticated Service Access |

---

## 1. Executive Summary

**Redeemer** is an introductory Linux machine on Hack The Box focused on enumerating an exposed network service running without authentication.

During reconnaissance, an open TCP port hosting an unauthenticated `<REDACTED_SERVICE>` instance was identified. By connecting remotely using the appropriate command-line client and querying the internal data store, sensitive information was retrieved directly without credentials.

---

## 2. Reconnaissance & Enumeration

### 2.1 Port & Service Scanning (Nmap)

A full TCP port scan followed by service version detection was performed against the target to identify open ports and running services:

~~~bash
nmap -p- --min-rate 2000 <TARGET_IP>
nmap -sV -sC -p <PORT> <TARGET_IP>
~~~

**Scan Output:**

~~~text
PORT       STATE SERVICE            VERSION
<PORT>/tcp open  <REDACTED_SERVICE> <REDACTED_VERSION>
~~~

#### Key Findings:
* **Port `<PORT>/tcp` (Open):** Hosting `<REDACTED_SERVICE>` (`<REDACTED_VERSION>`), reachable externally without access controls.

---

## 3. Exploitation / Service Interaction

### 3.1 Connecting to the Service

Using the standard command-line client for `<REDACTED_SERVICE>`, a remote session was established with the target host:

~~~bash
<CLIENT_UTILITY> <HOST_FLAG> <TARGET_IP>
~~~

The server accepted the connection immediately without requiring authentication, confirming a misconfigured, unauthenticated deployment.

### 3.2 Server & Data Store Enumeration

Once connected to the interactive service prompt (`<TARGET_IP>:<PORT>>`), server metadata and internal storage details were inspected:

~~~text
<INFO_COMMAND>
~~~

Reviewing the server output revealed the running `<REDACTED_VERSION>` along with the active storage index containing stored entries.

### 3.3 Retrieving Stored Values

After identifying the active storage index, it was selected and all stored keys were enumerated to extract the target value:

~~~text
<SELECT_DB_COMMAND> <DB_INDEX>
<LIST_KEYS_COMMAND>
<GET_VALUE_COMMAND> <KEY_NAME>
~~~

* `<SELECT_DB_COMMAND> <DB_INDEX>` — Switches to the target storage index.
* `<LIST_KEYS_COMMAND>` — Enumerates all available keys inside the selected index.
* `<GET_VALUE_COMMAND> <KEY_NAME>` — Reads the value stored under the target key.

---

## 4. Remediation & Security Takeaways

1. **Enforce Authentication:** Configure strong authentication credentials in the service configuration file so unauthenticated connections are rejected.
2. **Restrict Network Binding:** Bind the service strictly to localhost (`127.0.0.1`) when remote network access is unnecessary, and block `<PORT>/tcp` at the firewall level.
3. **Disable Dangerous Commands:** Restrict or disable high-risk administrative commands in production environments to prevent unauthorized inspection or modification.
