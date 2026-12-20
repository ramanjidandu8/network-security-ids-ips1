# Building a Secure Network with an IDS / IPS

A hands-on network security lab: a Debian server protected by three layers of
defence, tested with real attacks.

## What I built
- **Firewall (UFW)** — default-deny, only the needed port open
- **IDS (Suricata)** — custom rules detecting ICMP floods, SYN floods and port scans
- **Automated response (fail2ban)** — bans an attacker after repeated failed logins

## Attacks simulated
| Attack | Tool | Detected by |
|---|---|---|
| ICMP flood | hping3 | Suricata (ICMPtest) |
| SYN flood | hping3 | Suricata (SYNtest) |
| Port scan | nmap | Suricata (SSHtest) |
| Brute force | hydra | fail2ban (auto-ban) |

## Result
Suricata logged 1.29M+ alerts across the attacks, and fail2ban automatically
blocked the attacking IP. Full write-up and screenshots are in the PDF report.

## Environment
Debian 13, Suricata 7.0.10, run in UTM on an Apple Silicon Mac.
