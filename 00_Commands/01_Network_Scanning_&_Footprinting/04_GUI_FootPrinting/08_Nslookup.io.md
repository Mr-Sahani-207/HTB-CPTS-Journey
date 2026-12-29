
# NsLookup.io

## What is it?
**NsLookup.io** is a free, web-based **DNS Lookup tool**. It allows you to check the DNS records of any domain directly in your web browser without using a terminal or command-line tools (like `nslookup` or `dig`).

## Key Uses in Cybersecurity (Passive Recon)
- **No direct contact:** Queries are sent from NsLookup.io's servers, not from your own IP address.
- **Clean output:** Shows all DNS records in an easy-to-read table format.
- **Multi-server check:** Lets you compare DNS records across different resolvers (e.g., Google, Cloudflare, Quad9) to check propagation.

## Important DNS Records You Can Check
| Record | Meaning | What it reveals |
| :--- | :--- | :--- |
| **A** | IPv4 Address | The main server IP of the website. |
| **AAAA** | IPv6 Address | The IPv6 address of the server. |
| **MX** | Mail Exchange | Email provider (e.g., Google Workspace, Microsoft 365). |
| **TXT** | Text Record | Domain verification codes and email security rules (SPF, DMARC). |
| **NS** | Name Server | Where the domain's DNS is hosted (e.g., Cloudflare, GoDaddy). |
| **CNAME** | Canonical Name | Subdomain aliases pointing to another domain or service. |

## Quick Comparison: Terminal vs Web
- **Terminal (`nslookup` / `dig`):** Best for speed, scripting, automation, and local lab testing.
- **NsLookup.io:** Best for quick passive reconnaissance and keeping your local IP hidden from the target's DNS server.
