# Linux, Security Tools & Reconnaissance Lab

**Codomax Digital Solutions – Internship, Module 02**
**Author:** Usha Nandhini C

## Objectives
1. Learn Linux fundamentals (files, directories, permissions, users, groups, processes, security basics)
2. Understand passive vs active reconnaissance, DNS/domain information gathering, network enumeration
3. Use Nmap, Wireshark, Burp Suite and OWASP ZAP
4. Build a Controlled Reconnaissance Lab and document findings safely

## Contents
| File | Description |
|------|-------------|
| [01-linux-fundamentals.md](01-linux-fundamentals.md) | Commands and notes on Linux basics |
| [02-reconnaissance.md](02-reconnaissance.md) | Passive vs active recon, DNS, enumeration |
| [03-security-tools.md](03-security-tools.md) | Nmap, Wireshark, Burp Suite, OWASP ZAP |
| [04-controlled-lab.md](04-controlled-lab.md) | Lab setup, scans performed, findings report |
| `screenshots/` | Evidence screenshots from my lab |
| `logs/` | Raw command outputs (nmap, etc.) |

## Ethics & Legal Note
All scanning was done only on systems I own or am explicitly allowed to test
(my own VM lab and `scanme.nmap.org`, which permits light scanning).
No unauthorized targets were tested.

## Key Learning
- Linux permissions, users and groups are the base of system security, and misconfigured SUID files or weak permissions can lead to privilege escalation.
- Passive recon (WHOIS, DNS records) gathers information without touching the target, while active recon (Nmap) interacts with it directly and needs authorization.
- Nmap shows open ports and service versions, and Wireshark shows how those scans look at packet level (SYN and RST packets).
- Burp Suite and OWASP ZAP help find web vulnerabilities like missing security headers, and unencrypted protocols such as HTTP, FTP and Telnet expose data.
- Always work only inside an authorized scope, like my own isolated lab.
