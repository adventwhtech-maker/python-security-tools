# 02 — Network Journey

Networking fundamentals applied directly to penetration testing.  
Understanding how traffic works = understanding how to attack it.

## Structure

```
02-network-journey/
├── osi-model/           # layer breakdown + attack surface per layer
├── tcp-ip/              # handshake, flags, packet structure
├── http-https/          # methods, headers, status codes, interception
├── dns/                 # records, zone transfer, subdomain enum
├── ports/               # common ports + services reference
├── packet-analysis/     # Wireshark + tcpdump captures
└── nmap/                # scan techniques + output analysis
```

## Command Reference

| Tool | Command | Purpose |
|------|---------|---------|
| Nmap | `nmap -sV -sC target` | version + default scripts |
| Nmap | `nmap -p- target` | all ports scan |
| Nmap | `nmap -A -T4 target` | aggressive scan |
| Nmap | `nmap -sU -p 53,161 target` | UDP scan |
| tcpdump | `tcpdump -i eth0 port 80` | capture HTTP traffic |
| tcpdump | `tcpdump -w capture.pcap` | save to file |
| dig | `dig target.com ANY` | full DNS lookup |
| dig | `dig axfr @ns target.com` | zone transfer attempt |
| curl | `curl -v https://target` | verbose HTTP request |
| curl | `curl -I target` | headers only |

## Ports — Must Know

| Port | Service | Attacker Interest |
|------|---------|------------------|
| 21 | FTP | anonymous login, file read |
| 22 | SSH | brute force, key abuse |
| 23 | Telnet | cleartext credentials |
| 25 | SMTP | email enumeration |
| 53 | DNS | zone transfer, enum |
| 80 | HTTP | web attack surface |
| 443 | HTTPS | web attack surface |
| 445 | SMB | file share, relay attacks |
| 3306 | MySQL | direct DB access |
| 3389 | RDP | brute force, hijack |
| 8080 | HTTP alt | dev servers, misconfig |

## Progress

| Topic | Status |
|-------|--------|
| OSI Model | Not started |
| TCP/IP + 3-way handshake | Not started |
| HTTP/HTTPS deep dive | Not started |
| DNS enumeration | Not started |
| Nmap scanning techniques | Not started |
| Wireshark packet capture | Not started |

## Resources
- Wireshark (wireshark.org) — free
- Professor Messer Network+ (YouTube) — free
- nmap.org/book/man.html — official docs
