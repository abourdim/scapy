# 📦🐍 Scapy Kids Lab — Protocol Playground

> بِسْمِ ٱللَّٰهِ ٱلرَّحْمَٰنِ ٱلرَّحِيمِ

## Overview

**Scapy Kids Lab** is an interactive educational web app that teaches kids (and adults!) network packet fundamentals through a visual simulation inspired by Python's Scapy library.

**Version:** 1.1.0  
**License:** Educational Use

## Features

- **16 Interactive Protocol Demos** — TCP Handshake, UDP, ICMP Ping, DNS, ARP, TLS, and more
- **Simulated Scapy Console** — Type commands like `IP(dst="10.0.0.1")/TCP(dport=80)` and see results
- **Visual Packet Builder** — Watch packets fly between hosts with animated diagrams
- **Packet Inspector** — See every field of every layer, color-coded
- **Hex Viewer** — Raw bytes with layer highlighting
- **3-Level System** — Newb (analogies) → Explorer (technical) → Developer (architecture)
- **Security Zone** — Defensive-only cybersecurity education
- **Challenges & Quizzes** — Test your knowledge, earn stars
- **Trilingual Design** — Supports AR/EN/FR concepts
- **Islamic Geometric Design** — Elegant, respectful, culturally inclusive
- **100% Local** — No server, no tracking, no cookies, no real network traffic
- **Privacy-First** — Everything runs in your browser

## Quick Start

1. Download or extract `scapy-kids-lab-v1.1.0.zip`
2. Open `index.html` in any modern web browser
3. That's it! No installation, no server, no dependencies.

## File Structure

```
scapy-kids-lab-v1.1.0/
├── index.html          ← Main application
├── help.html           ← Help & glossary page
├── faq.html            ← Frequently asked questions
└── docs/
    ├── README.md       ← This file
    ├── README.html     ← HTML version
    ├── HOWTO.md        ← Detailed usage guide
    ├── HOWTO.html      ← HTML version
    ├── CHANGES.md      ← Changelog
    └── CHANGES.html    ← HTML version
```

## Demos Included

| # | Demo | Scapy Command | Protocol |
|---|------|--------------|----------|
| 1 | Your First Packet | `IP(dst="...")` | IP |
| 2 | Stack Layers | `Ether()/IP()/TCP()` | Ether/IP/TCP |
| 3 | Show Details | `.show()` | IP/TCP |
| 4 | One-Line Summary | `.summary()` | Ether/IP/UDP |
| 5 | Hex View | `hexdump()` | IP/TCP |
| 6 | Explore Fields | `ls(TCP)` | TCP |
| 7 | Send & Forget | `send()` | IP/ICMP |
| 8 | Send & Wait Reply | `sr1()` | IP/ICMP |
| 9 | Sniff Packets | `sniff()` | Mixed |
| 10 | TCP 3-Way Handshake | SYN→SYN-ACK→ACK | TCP |
| 11 | TCP Teardown | FIN/RST | TCP |
| 12 | UDP Fire & Forget | `IP()/UDP()/data` | UDP |
| 13 | ICMP Ping | `IP()/ICMP()` | ICMP |
| 14 | DNS Query | `IP()/UDP()/DNS()` | DNS |
| 15 | ARP Who-Has | `Ether()/ARP()` | ARP |
| 16 | TLS Concept | Encryption visual | TLS |

## Tech Stack

- HTML5 + CSS3 + Vanilla JavaScript
- Zero external dependencies (except Google Fonts)
- No build step, no framework, no server

## Security Policy

This lab teaches **defensive security only**. It does NOT provide exploit code, attack tools, or offensive techniques. All simulations are educational and safe.

## Values

- Islam-friendly, culturally respectful
- Privacy-first, local-first
- Ethical, educational, and fun
- Inclusive and accessible

---

*"Whoever takes a path seeking knowledge, Allah makes easy for him a path to Paradise."* 🌟
