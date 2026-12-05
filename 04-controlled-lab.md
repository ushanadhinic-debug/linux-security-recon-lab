# 04 - Controlled Reconnaissance Lab

## Lab setup

- Host: Android Mobile Phone
- Environment: Termux
- Tool Used: Nmap
- Target: scanme.nmap.org
- Network: Mobile Data (5G)

Nmap scanning was performed using Termux on an Android device.

## Scope & Rules

- In scope: scanme.nmap.org (authorized Nmap test server).
- Only permitted Nmap testing was performed.
- Out of scope: All other systems.

## Tasks Performed

- [x] Nmap scan using Termux on Android.
- [x] Identified open TCP ports and running services.
- [x] Saved Nmap scan output in "logs/nmap-scan.txt".
- [ ] Wireshark capture (Not performed).
- [ ] Burp Suite testing (Not performed).
- [ ] OWASP ZAP scan (Not performed).

## Findings

| # | Finding | Evidence | Risk | Mitigation |
|---|---|---|---|---|
| 1 | SSH (22/tcp) is open | Nmap output | Not assessed | Review service exposure |
| 2 | HTTP (80/tcp) is open | Nmap output | Not assessed | Review service configuration |
| 3 | Nping-echo (9929/tcp) is open | Nmap output | Low/Medium/Low | Review service necessity |

## Conclusion

I learned how to use Nmap through Termux on an Android device.
I identified open ports and running services.
This lab helped me understand basic network reconnaissance.
