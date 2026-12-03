# 04 - Controlled Reconnaissance Lab

## Lab setup
- Host: (your laptop OS)
- Hypervisor: VirtualBox / VMware
- Attacker VM: Kali Linux (or Ubuntu with tools installed)
- Target VM: Metasploitable 2 / DVWA / OWASP Juice Shop (Docker)
- Network: **Host-only adapter** (isolated, no internet exposure)

```
[Kali VM 192.168.56.10] <---host-only---> [Target VM 192.168.56.101]
```

Install Juice Shop (optional):
```bash
docker run -d -p 3000:3000 bkimminich/juice-shop
```

## Scope & rules
- In scope: my own VMs only (192.168.56.0/24); `scanme.nmap.org` for light Nmap tests
- Out of scope: everything else

## Tasks performed (tick after doing)
- [ ] 1. Host discovery: `nmap -sn 192.168.56.0/24` -> `logs/01-host-discovery.txt`
- [ ] 2. Full port scan: `nmap -p- -sV <target>` -> `logs/02-port-scan.txt`
- [ ] 3. OS/aggressive scan: `nmap -A <target>` -> `logs/03-aggressive.txt`
- [ ] 4. Wireshark capture of the scan -> `screenshots/wireshark-scan.png`
- [ ] 5. Burp: intercepted a login request -> `screenshots/burp-intercept.png`
- [ ] 6. ZAP automated scan report -> `screenshots/zap-alerts.png`
- [ ] 7. WHOIS/DNS lookup for `scanme.nmap.org` -> `logs/04-dns.txt`

## Findings (replace with YOUR real results)
| # | Finding | Evidence | Risk | Mitigation |
|---|---------|----------|------|------------|
| 1 | e.g., FTP (21) open with outdated version | nmap output | High | Disable/upgrade, use SFTP |
| 2 | e.g., Telnet (23) open | nmap output | High | Disable, use SSH |
| 3 | e.g., Missing security headers (ZAP) | ZAP alert | Medium | Add CSP, X-Frame-Options |
| 4 | e.g., HTTP traffic visible in plain text | Wireshark | Medium | Enforce HTTPS |

## Conclusion
(2-3 lines: what you learned, what was most interesting, how defenders can reduce exposure)
