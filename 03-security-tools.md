# 03 - Essential Security Tools

## Nmap
```bash
nmap -sn 192.168.56.0/24                 # ping sweep
nmap -sS -sV -O <target>                 # SYN scan + versions + OS
nmap -p 1-1000 -T4 <target>
nmap -A <target>                         # aggressive: OS, version, scripts, traceroute
nmap --script vuln <target>              # NSE vulnerability scripts
nmap -oN logs/nmap-scan.txt <target>     # save output
```
Port states: open / closed / filtered.

## Wireshark
- Capture on an interface, apply **display filters**:
  - `ip.addr == 192.168.56.101`
  - `tcp.port == 80`, `http`, `dns`, `icmp`
  - `tcp.flags.syn == 1 && tcp.flags.ack == 0` (SYN scan packets)
- Follow TCP stream: right-click packet -> Follow -> TCP Stream
- What to observe: capture an Nmap scan in Wireshark and see SYN packets / RST replies.
- Lesson: unencrypted HTTP/FTP/Telnet exposes credentials; use HTTPS/SSH.

## Burp Suite (Community)
1. Set browser proxy to `127.0.0.1:8080`
2. **Proxy** -> Intercept requests/responses
3. **Repeater** -> modify and resend requests
4. **Intruder** (limited in Community) -> payload testing
5. Target: DVWA / OWASP Juice Shop running locally only

## OWASP ZAP
1. Launch ZAP -> **Automated Scan** -> enter local target URL (e.g., `http://localhost:3000`)
2. Spider + Active Scan
3. Review **Alerts** (risk: High/Medium/Low/Info) and export report (HTML)

## Tool comparison
| Tool | Used for |
|---|---|
| Nmap | Network/port/service discovery |
| Wireshark | Packet capture and analysis |
| Burp Suite | Manual web app testing via proxy |
| OWASP ZAP | Automated web vulnerability scanning |
