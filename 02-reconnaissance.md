# 02 - Reconnaissance

## Passive vs Active
| | Passive | Active |
|---|---|---|
| Interaction with target | None (public sources only) | Direct (sends packets) |
| Detection risk | Very low | Can be logged / detected |
| Examples | WHOIS, DNS records, Google dorking, Shodan, certificate transparency | Nmap scans, banner grabbing, directory brute-force |
| Permission needed | Generally no | **Yes, always** |

## DNS / domain information gathering
```bash
whois example.com
nslookup example.com
dig example.com ANY
dig example.com MX
dig example.com NS
dig example.com TXT
dig -x <IP>                      # reverse lookup
host -t a example.com
```
Record types: A (IPv4), AAAA (IPv6), MX (mail), NS (name servers), TXT (SPF/verification), CNAME (alias), SOA.

Subdomain discovery (passive): crt.sh, `theHarvester -d example.com -b duckduckgo`.

## Network enumeration
- Host discovery: `nmap -sn 192.168.56.0/24`
- Port scan: `nmap -p- <target>`
- Service/version detection: `nmap -sV <target>`
- OS detection: `nmap -O <target>`
- Banner grabbing: `nc -v <target> 80`
- Web: `curl -I http://<target>`

## Recon workflow I followed
1. Define scope (only my lab / authorized targets)
2. Passive info gathering (WHOIS/DNS)
3. Host discovery -> port scan -> service detection
4. Document findings -> suggest mitigation
